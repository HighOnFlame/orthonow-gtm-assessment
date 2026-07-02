# Task 03 — Integration Design
### Landing page → HubSpot → WhatsApp (Karix) → Google Ads

## Architecture

On submit, the form does **not** use HubSpot's native embedded form or a client-side-only Zapier/Make trigger. Instead, the front end sends the validated payload (name, phone, clinic preference) via a direct `fetch()` POST to a small serverless function (Cloud Function / Vercel Edge Function) sitting behind our own endpoint. That function is the orchestrator and does three things in sequence:

1. **HubSpot** — calls the CRM Search API filtered on a custom `phone_number` property. If a match exists, it updates that contact (appends `Clinic Preference`, sets `Lead Status = New Enquiry`); if not, it creates a new contact via the Contacts API with `Source = Google Ads - Consultation Landing Page`.
2. **WhatsApp (Karix)** — immediately after the HubSpot write succeeds, it calls Karix's WhatsApp Business API with a pre-approved template message, sending the confirmation.
3. **Google Ads conversion** — fires server-side via the Google Ads Conversion API (or a server-side GTM container), rather than relying only on the client-side dataLayer push, so ad blockers or a closed tab after submit can't silently drop the conversion.

I chose a direct serverless call over Zapier/Make because the 2-minute WhatsApp SLA and the custom dedup logic (below) need synchronous control and sub-second latency that a third-party automation layer's polling/queue model doesn't reliably guarantee at this volume. Make/Zapier is a reasonable Phase-1 stopgap if dev time is the constraint, but I'd plan to replace it with the direct-call architecture as campaign volume grows.

## Biggest failure point

**HubSpot's default deduplication is keyed on email — and this form never collects email.** Without intervention, every submission will create a *new* contact, even from returning patients, fragmenting their record and breaking Lead Status tracking. The fix is to make `phone_number` a required, indexed custom property and always search-before-create on it via the API, as described above — never rely on HubSpot's native form dedup. If two patients submit with the same phone but different names (shared family phone, typo, etc.), the setup updates the existing contact's core fields but appends the new name to a `previous_enquiry_names` note field instead of silently overwriting it, and flags the contact for manual review rather than guessing which name is correct.

## Monitoring the 2-minute WhatsApp SLA

Breakpoints: Karix API downtime/rate-limiting, malformed phone numbers (missing `+91`, landlines), and orchestrator function cold starts or timeouts. I'd log a timestamp at form-submit and at WhatsApp-send-confirmed for every lead, alert (Slack/PagerDuty) whenever the gap exceeds ~90 seconds, and run a nightly reconciliation comparing HubSpot new-contact count against Karix sent-message count to catch silent failures that don't throw errors.
