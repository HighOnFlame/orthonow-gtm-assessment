# Task 01 — GTM Event Schema
### OrthoNow · Namoza Digital Growth Engagement

---

## 1. Full Event Schema

| Event Name | Trigger Type (GTM) | Key Parameters | Feeds Into (GA4) |
|---|---|---|---|
| `clinic_specialty_selected` | Custom Event (dataLayer push, fired on Step 1 submit of booking form) | `clinic_location`, `specialty`, `form_id` | Funnel Exploration (Step 1), Audience: "Started Booking" |
| `booking_details_entered` | Custom Event (dataLayer push, fired on Step 2 submit) | `clinic_location`, `specialty`, `preferred_date`, `form_id` | Funnel Exploration (Step 2), Audience: "Provided Contact Info" (retargeting) |
| `booking_confirmed` | Custom Event (dataLayer push, fired on Step 3 confirm — this is the true conversion) | `clinic_location`, `specialty`, `booking_id`, `preferred_date` | Conversions report, Google Ads import (see §3), Audience: "Booked Patients" (exclude from remarketing) |
| `call_now_click` | Click — Just Links / Click trigger filtered on `class contains "call-now"` | `click_url` (tel: link), `page_location`, `clinic_location` (blank on homepage, populated on clinic pages) | Engagement report, Audience: "High Intent — Call Clicks" |
| `whatsapp_chat_open` | Click trigger on floating widget element (`id = whatsapp-widget`) | `page_location`, `wa_link`, `device_category` | Engagement report, Audience: "WhatsApp Engagers" |
| `patient_guide_form_view` | Element Visibility (gated form enters viewport) | `page_location`, `guide_title` | Funnel Exploration (lead-magnet funnel) |
| `patient_guide_download` | Custom Event (dataLayer push, fired on gated form submit success, *before* PDF fires) | `guide_title`, `lead_source`, `form_id` | Conversions report (secondary/micro-conversion), Audience: "Content Downloaders" |
| `clinic_page_view` | Custom Event fired on page load of any of the 9 clinic pages (or GA4 config-level `page_view` with a `clinic_name` param populated via a dataLayer variable read from the CMS) | `clinic_name`, `city`, `page_location` | Pages & Screens report broken out by `clinic_name`, Audience: "Bengaluru Clinic Visitors" (per-city remarketing) |
| `blog_scroll_depth` | Scroll Depth trigger (thresholds 25/50/75/90%) | `percent_scrolled`, `page_location`, `article_title` | Engagement report, Audience: "Engaged Readers (75%+)" |
| `blog_article_read` | Custom Event, fired when Scroll Depth ≥ 90% **and** Timer trigger ≥ 30s on page (both conditions, to filter out fast-scrollers) | `article_title`, `article_category`, `time_on_page` | Content grouping report, Audience: "Educated Leads" (for nurture sequences) |

**Naming convention note:** all custom events use `snake_case`, verb-last where possible (`_click`, `_view`, `_confirmed`) so they read consistently in GA4's event list and don't collide with GA4's own automatically collected events (e.g. avoid re-using `scroll` or `click`).

---

## 2. Booking Form Funnel Tracking (3-Step)

### Why this needs custom dataLayer pushes, not native GTM triggers

The booking form is a single-page, JS-driven multi-step flow (no page reloads between steps). GTM's out-of-the-box triggers — Click, Form Submission, History Change — have no visibility into "which step of a JS state machine is currently showing." GTM only knows what the page tells it via the dataLayer. **The front-end developer has to instrument each step transition with an explicit `dataLayer.push()` call at the exact moment a step is successfully completed** (i.e., validation passes and the UI advances) — GTM cannot infer this on its own.

### Trigger setup in GTM
One Custom Event trigger per step, listening for the specific `event` name pushed by the front end:

- Trigger: `Booking – Step 1 Complete` → fires on Custom Event `booking_step1_complete`
- Trigger: `Booking – Step 2 Complete` → fires on Custom Event `booking_step2_complete`
- Trigger: `Booking – Step 3 Confirmed` → fires on Custom Event `booking_confirmed`

Each trigger fires a corresponding GA4 Event tag that maps the dataLayer variables into GA4 event parameters.

### dataLayer pushes (actual JSON, per step)

**Step 1 — Location + Specialty selected**
```json
{
  "event": "booking_step1_complete",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "{{clinic name}}",
  "specialty": "{{specialty selected}}"
}
```

**Step 2 — Name / phone / preferred date entered**
```json
{
  "event": "booking_step2_complete",
  "step_number": 2,
  "step_name": "contact_details_entered",
  "clinic_location": "{{clinic name}}",
  "specialty": "{{specialty selected}}",
  "preferred_date": "{{preferred date}}"
}
```

**Step 3 — Booking confirmed**
```json
{
  "event": "booking_confirmed",
  "step_number": 3,
  "step_name": "booking_confirmed",
  "clinic_location": "{{clinic name}}",
  "specialty": "{{specialty selected}}",
  "preferred_date": "{{preferred date}}",
  "booking_id": "{{booking id generated server-side}}"
}
```

**Implementation note for the front-end brief:** each push must fire at the point of successful step validation — not on button click alone (a click can fail validation and the user stays on the same step). If step 2 validation fails (e.g. invalid phone number), no `booking_step2_complete` event should fire; this is what makes the funnel numbers trustworthy rather than inflated by failed attempts.

### Surfacing drop-off in GA4 Funnel Exploration

1. Create a new **Funnel Exploration** in GA4.
2. Define steps in order: Step 1 = `booking_step1_complete`, Step 2 = `booking_step2_complete`, Step 3 = `booking_confirmed`.
3. Set the funnel to **closed** (each step must directly precede the next) so partial/out-of-order sequences don't inflate step-2 numbers.
4. Enable **"Show elapsed time"** to see how long users take between steps — long elapsed time on Step 2 usually signals form friction (e.g. phone validation errors), not disinterest.
5. Add breakdown dimension `clinic_location` — this surfaces whether drop-off is uniform or concentrated at specific clinics (which can indicate a location-specific issue, e.g. no available slots).
6. The funnel visualization directly reports step-over-step % drop-off; export this weekly to flag when Step 1→2 or Step 2→3 drop exceeds baseline.

---

## 3. Conversion Action to Import into Google Ads

**Import `booking_confirmed` (Step 3), not `call_now_click` or `booking_step1_complete`.**

**Why:** Google Ads' Smart Bidding strategies (Maximize Conversions / Target CPA) optimize toward whatever conversion action they're given, and they will optimize aggressively toward the *cheapest* signal available. `call_now_click` and Step-1 events are easy to trigger (low intent, low friction) — importing either would train Ads to chase clicks and page-loads, not actual patients. `booking_confirmed` is the only event in this schema that represents a completed, real business outcome (a patient actually booked a slot) and carries parameters (`clinic_location`, `specialty`) that let Ads' bidding models learn which audiences convert at the bottom of the funnel, not just the top. Everything else in the schema (`whatsapp_chat_open`, `patient_guide_download`, `call_now_click`) is better used as a GA4-side **secondary/micro-conversion** for nurture and remarketing audiences, not as the primary bid-optimization signal in Ads.
