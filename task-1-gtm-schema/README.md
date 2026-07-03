# Task 01 — GTM Event Schema
### OrthoNow · Google Tag Manager & GA4 Tracking Implementation
**Prepared by:** MarTech Engineering, Namoza
**Client:** OrthoNow (9 clinics — Bengaluru, Hyderabad, Chennai)
**Scope:** Full-funnel event tracking prior to paid campaign launch

---

## 1. Overview

OrthoNow is currently running GA4 with pageview-only tracking and no GTM container. Before any paid media spend goes live, we need instrumentation across five interaction surfaces: the 3-step booking form, click-to-call, WhatsApp chat, the gated Patient Guide download, and blog engagement (scroll depth).

This document defines every event to be implemented, how each is triggered, what data it carries, and where it surfaces in GA4. It also flags the one implementation detail that determines whether this whole schema actually works: **the booking form cannot be tracked with native GTM triggers alone.**

---

## 2. Complete GTM Event Schema

| # | Event Name | Trigger Type | Key Parameters (min. 3) | GA4 Report / Audience | Business Purpose |
|---|---|---|---|---|---|
| 1 | `clinic_page_view` | GTM **History Change** / Page View trigger, filtered by URL path regex `/clinics/*` | `clinic_name`, `clinic_city`, `page_location` | Engagement → Pages and Screens; feeds "Clinic Interest by City" audience | Identify which clinic locations generate the most organic interest, to prioritize local ad spend |
| 2 | `call_now_click` | **Click — Just Links / All Elements**, triggered on `class="call-now-btn"` or `tel:` href | `click_url` (the tel: number), `page_location`, `click_text`, `clinic_name` (if on a clinic page) | Engagement → Events; custom conversion; "High-Intent Callers" audience | Primary offline-conversion proxy — call intent is the highest-intent action available pre-booking |
| 3 | `whatsapp_widget_open` | **Click — All Elements**, target = floating WhatsApp button `id="wa-widget-toggle"` | `page_location`, `device_category`, `session_engaged` | Engagement → Events | Measures interest in the lowest-friction contact channel |
| 4 | `whatsapp_chat_initiated` | **Click — Just Links**, target = `a[href*="wa.me"]` | `click_url`, `page_location`, `clinic_name` | Engagement → Events; marked as **Key Event (conversion)** | Captures the actual hand-off to WhatsApp, not just widget open — this is the real intent signal |
| 5 | `booking_step_1_complete` | **Custom Event** trigger listening for `dataLayer.push` event name `booking_step_complete` where `step_number == 1` | `step_number`, `step_name`, `clinic_location`, `specialty` | Engagement → Events; first node in Funnel Exploration | Tracks entry into the booking funnel and specialty demand by clinic |
| 6 | `booking_step_2_complete` | **Custom Event** trigger, `booking_step_complete` where `step_number == 2` | `step_number`, `step_name`, `preferred_date`, `clinic_location` | Funnel Exploration node 2 | Identifies drop-off at the contact-info step (highest-friction step in most healthcare forms) |
| 7 | `booking_step_3_complete` / `booking_confirmed` | **Custom Event** trigger, `booking_step_complete` where `step_number == 3`, OR dedicated `booking_confirmed` push | `step_number`, `clinic_location`, `specialty`, `booking_id` | Funnel Exploration final node; **Key Event (conversion)**; primary Google Ads import | The core business conversion — an actual confirmed appointment |
| 8 | `booking_form_start` | **Custom Event**, fires on first field interaction inside the booking form (`dataLayer.push` from front-end on first `focus`) | `page_location`, `clinic_location` (if pre-selected via URL param) | Funnel Exploration entry benchmark | Distinguishes "viewed form" from "engaged with form" — needed to calculate true step-1 abandonment, not just page-view-to-step-1 |
| 9 | `patient_guide_gate_view` | **Element Visibility** trigger on the gated download form container | `page_location`, `guide_title` | Engagement → Events | Measures how many visitors reach the gate vs. how many convert on it |
| 10 | `patient_guide_download_complete` | **Custom Event**, `dataLayer.push` fired after gate form submit + before/at PDF trigger | `guide_title`, `page_location`, `lead_source` | Engagement → Events; **Key Event**; feeds "Content Nurture" audience for remarketing | Captures a secondary, lower-intent lead-gen conversion for remarketing into the booking funnel |
| 11 | `blog_scroll_25` | **Scroll Depth** built-in GTM trigger, 25% vertical | `page_path`, `page_title` | Engagement → Events | Baseline reach measurement for content |
| 12 | `blog_scroll_50` | **Scroll Depth**, 50% vertical | `page_path`, `page_title` | Engagement → Events | Mid-article engagement signal |
| 13 | `blog_scroll_90` | **Scroll Depth**, 90% vertical | `page_path`, `page_title`, `time_on_page` (from a Timer trigger running in parallel) | Engagement → Events; feeds "Engaged Readers" remarketing audience | Proxy for "read to completion" — used to build a warm-content remarketing audience for the booking campaign |
| 14 | `form_error` | **Custom Event**, `dataLayer.push` fired by front-end on client-side validation failure at any booking step | `step_number`, `error_field`, `error_type` | Engagement → Events (diagnostic, not a Key Event) | Surfaces UX friction points (e.g., phone number validation failing) that inflate drop-off but aren't a demand problem |
| 15 | `outbound_click` | GTM **built-in Click trigger** with "outbound" checkbox enabled | `click_url`, `link_domain`, `page_location` | Engagement → Events | Tracks exits to third-party review platforms (Google Reviews, Practo) used as trust elements |

**Naming convention used throughout:** `snake_case`, verb-last where possible (`_complete`, `_click`, `_view`), consistent with GA4's recommended event naming so these map cleanly to Key Events without relying on GA4's auto-generated variants.

---

## 3. Booking Form Funnel — Step-Level Tracking

### 3.1 Why this needs custom `dataLayer.push()` calls

The booking form is a **single-page, JS-driven multi-step form** — likely React/Vue-style state toggling or show/hide divs, not separate URLs. GTM's native triggers (Page View, History Change, Element Visibility, built-in Click) have no way to know that "step 2" has been reached, because **no navigation event occurs** and no DOM element reliably marks a step transition across all possible implementations.

GTM cannot infer "the user is now looking at step 2 of the form." It can only react to something that already happened in the browser. That means:

- GTM **listens** for events.
- It does **not generate** application-state events on its own.
- Someone has to tell the dataLayer, in code, the moment a step actually completes.

That someone is the **front-end developer**, not GTM, and not GA4. This is the single most common failure point in healthcare/lead-gen funnel tracking — teams assume GTM "just knows" form progress and end up with a funnel that only ever shows step 1 and step 3, because nothing pushed step 2.

### 3.2 Required `dataLayer.push()` calls (production-ready JSON)

These must be added directly into the booking form's JavaScript by the front-end dev, fired at the exact moment each step's validation passes and the user advances — not on page load, not on step render.

**Step 1 — Location + Specialty Selected**
```json
{
  "event": "booking_step_complete",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "OrthoNow Indiranagar",
  "specialty": "Knee & Sports Injury",
  "form_id": "consultation_booking_form"
}
```

**Step 2 — Contact Details Entered**
```json
{
  "event": "booking_step_complete",
  "step_number": 2,
  "step_name": "contact_details_entered",
  "clinic_location": "OrthoNow Indiranagar",
  "preferred_date": "2026-07-08",
  "form_id": "consultation_booking_form"
}
```
*Note: do not push raw `name` or `phone` values into the dataLayer — these are PII and must not flow into GA4/GTM. Only structured, non-identifying metadata is pushed here.*

**Step 3 — Booking Confirmed**
```json
{
  "event": "booking_step_complete",
  "step_number": 3,
  "step_name": "booking_confirmed",
  "clinic_location": "OrthoNow Indiranagar",
  "specialty": "Knee & Sports Injury",
  "booking_id": "ORTHO-20260702-0417",
  "form_id": "consultation_booking_form"
}
```

**Supporting event — Step Entry Benchmark (recommended addition)**
```json
{
  "event": "booking_form_start",
  "form_id": "consultation_booking_form",
  "clinic_location": "unset",
  "trigger_field": "first_field_focus"
}
```
This fires on the very first field interaction, before step 1 is complete. Without it, "step 1 abandonment" is invisible — GA4 would only ever see people who *finished* step 1, never people who opened the form and left mid-step-1.

### 3.3 GTM Configuration

For each step, a **Custom Event trigger** is created in GTM:
- Trigger type: Custom Event
- Event name: `booking_step_complete`
- Fires on: "Some Custom Events" → condition `step_number equals 1` (repeat for 2 and 3)
- Each trigger fires a corresponding GA4 Event tag (`booking_step_1_complete`, etc.) that reads `step_number`, `step_name`, `clinic_location`, and `specialty` as Data Layer Variables and maps them to GA4 event parameters.

### 3.4 Surfacing Drop-off in GA4 Funnel Exploration

1. In GA4 → Explore → **Funnel Exploration**, build an **open funnel** (not closed) so partial completions are visible rather than discarded.
2. Steps, in order:
   - Step 1: `booking_form_start`
   - Step 2: `booking_step_1_complete` (`step_number = 1`)
   - Step 3: `booking_step_1_complete` → filtered version representing `step_number = 2`
   - Step 4: `booking_step_1_complete` → filtered version representing `step_number = 3` (confirmed)
3. Enable **"Show elapsed time"** to see how long users take between steps — useful for identifying whether step 2 (contact details) is a data-entry friction point vs. a trust/hesitation point.
4. Segment the funnel by `clinic_location` and `device_category`. In our experience with healthcare booking funnels, mobile drop-off between step 2 and step 3 is disproportionately high — this segmentation is what surfaces that.
5. The **step-over-step % drop** GA4 computes automatically becomes the weekly optimization metric the performance marketing team reports against.

---

## 4. Recommended Google Ads Conversion Import

**Import: `booking_step_3_complete` (booking_confirmed)**

**Why this one, and not `whatsapp_chat_initiated`, `call_now_click`, or `patient_guide_download_complete`:**

- **It's the actual business outcome**, not a proxy for intent. Google Ads' bidding algorithms (Target CPA / Maximize Conversions) optimize toward whatever conversion action is imported — feeding it a soft signal like WhatsApp-open or call-click teaches Smart Bidding to chase clicks that *look* like intent but don't reliably convert into a booked appointment. For a healthcare vertical where the value of a booking vastly outweighs the value of a chat click, optimizing on the wrong signal actively misallocates spend.
- **It's low-volume but high-fidelity**, which is exactly what Smart Bidding needs to learn the right audience — call-click and WhatsApp events are 5–10x more frequent but far noisier (many are shoppers/duplicates, not converters).
- **Call-click remains valuable but is better imported later as a secondary/observed conversion** once call volume is high enough for accurate CPA modeling, and once call tracking (e.g., call recording/duration via a service like CallRail) confirms genuine booking intent rather than a bounce.
- Patient Guide downloads are useful as a **remarketing audience trigger**, not a paid conversion goal — importing it would dilute Smart Bidding with low-intent content downloaders.

**Conversion setup notes:**
- Import via GA4 → Admin → linked Google Ads account → mark `booking_step_3_complete` as a **Key Event**, then import it directly from the GA4/Google Ads link (no separate gtag.js conversion tag needed, since GA4 is already deployed via GTM).
- Set attribution model to **data-driven** and count as "Every" conversion initially, moving to "One" per session once volume supports cleaner CPA reporting.

---

## 5. Implementation Notes — Who Writes the dataLayer Push

This is worth stating explicitly because it's where most GTM implementations for multi-step forms fail:

- **GTM's job:** listen for dataLayer events and route them into GA4/Ads tags. It has zero visibility into JavaScript application state, React/Vue component state, or which "step" is currently rendered — unless that state change is explicitly announced to it.
- **The front-end developer's job:** insert `window.dataLayer.push({...})` calls at the exact point in the form's validation/submit logic where a step is confirmed complete — after client-side validation passes, before/as the UI transitions to the next step.
- **My role as the tracking implementer:** specify the exact event names, parameter keys, and firing conditions (this document), then brief the front-end dev with the JSON contract above so there's no ambiguity about *what* to push and *when*.

**Briefing the front-end dev for Step 2 specifically**, as an example of how this handoff works in practice:
1. Locate the "Continue" button handler for the contact-details step (step 2 of the form).
2. After client-side validation succeeds (name, phone, preferred date all valid) but *before* transitioning to step 3, insert the `dataLayer.push()` shown in §3.2 for step 2.
3. Confirm `clinic_location` is pulled from the value selected in step 1 (likely held in component state or a hidden field), not re-typed.
4. **Do not** include `name` or `phone` fields in the push — GA4 must not receive PII.
5. Verify in the browser console (`window.dataLayer`) that the object appears exactly once per completed step, not on every re-render or validation retry.
6. QA in GTM Preview mode: confirm the Custom Event trigger fires and the GA4 tag sends the event with all four parameters populated.

Without this handoff, GTM Preview mode will show step 1 and step 3 firing (since step 3 = final submit, which is often already instrumented as a "form submitted" event) but step 2 will be permanently invisible — producing a funnel that looks like a 100% step-1-to-step-3 pass-through, which is not real and will mislead the performance marketing team into thinking the form has no friction when it does.
