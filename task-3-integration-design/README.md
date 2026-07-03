# Task 03 — Integration Design
### OrthoNow Landing Page → HubSpot → WhatsApp (Karix) → Google Ads

---

## End-to-End Architecture

I'd route the form through a **direct server-side API call from a lightweight middleware endpoint**, not native HubSpot embed and not Zapier/Make.

**Flow:** Landing page form → our own backend endpoint (a small serverless function, e.g. AWS Lambda / Cloud Function) → fans out to three destinations in parallel-but-sequenced order:

1. **HubSpot Contacts API (`PATCH /crm/v3/objects/contacts` with `idProperty=phone`)** — not the native HubSpot form embed, because native embeds dedupe on email by default and OrthoNow doesn't collect email. Calling the API directly lets us explicitly set the dedup key to phone, upsert (create-or-update) in one call, and set `Name`, `Clinic Preference`, `Source = Google Ads - Consultation Landing Page`, and `Lead Status = New Enquiry` precisely. This call must complete (or be confirmed queued) *before* step 2 fires, since the WhatsApp message should reference a real contact record.
2. **Karix WhatsApp Business API** — triggered immediately after HubSpot returns success, using a pre-approved WhatsApp template (required for business-initiated messages outside a 24-hour session window). Template is parameterized with name and clinic.
3. **Google Ads conversion** — fired client-side via the existing GTM `consultation_form_submitted` dataLayer event (already implemented in Task 2), independent of the backend call, so a CRM/WhatsApp failure never blocks ad platform optimization data.

I chose a **direct API call over Zapier/Make** because this flow needs sub-2-minute reliability and phone-based dedup logic that off-the-shelf automation tools handle poorly — Zapier's HubSpot connector defaults to email-based matching too, and adds 15–60 seconds of polling latency per step, which eats directly into the WhatsApp SLA.

## Biggest Failure Point + Fallback

**The biggest risk is the HubSpot phone-number dedup itself.** If two different patients submit with the same phone number (a shared family phone is common in Indian healthcare lead gen) but different names, a naive upsert-on-phone will silently overwrite the first patient's name and lead status with the second's — losing the first enquiry entirely.

**Fallback:** before upserting, query HubSpot by phone. If a contact exists with a *different* name than the incoming submission, don't overwrite — instead create a **new, separate contact** and add a custom property `alternate_contact_name` plus a note on the original contact flagging the conflict, so a coordinator manually reconciles it. This preserves both leads instead of silently destroying one.

## Protecting the 2-Minute WhatsApp SLA

What could break it: Karix API downtime or rate-limiting, HubSpot API latency/timeout blocking the sequential call, template message getting rejected (approval/category mismatch), or the backend function cold-starting under low traffic.

**Monitoring:** the backend logs a timestamp at form-submit and at WhatsApp-send-confirmation for every lead, with the delta pushed to a lightweight dashboard (or simply a Slack alert via webhook) if it exceeds 90 seconds. Failed Karix sends get retried once immediately, then queued with a fallback SMS via the same gateway if WhatsApp delivery isn't confirmed within the SLA window, so no patient is left without any confirmation.
