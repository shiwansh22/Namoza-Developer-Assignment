# OrthoNow — GTM Event Schema (Task 01)

## 1. Event Schema (all tracked interactions)

| Event Name | Trigger Type (GTM) | Key Parameters | GA4 Report / Audience Feed |
|---|---|---|---|
| `booking_step_complete` (step 1) | Custom Event trigger — fires on `dataLayer.push()` from front-end when Step 1 is completed | `step_number`, `step_name`, `clinic_location`, `specialty` | Funnel Exploration (Step 1 of booking funnel); Audience: "Started Booking" |
| `booking_step_complete` (step 2) | Custom Event trigger, same event name, filtered on `step_number = 2` | `step_number`, `step_name`, `clinic_location`, `specialty`, `preferred_date` | Funnel Exploration (Step 2); Audience: "Booking — Contact Info Entered" (remarketing for drop-offs) |
| `booking_step_complete` (step 3 / confirmation) | Custom Event trigger, filtered on `step_number = 3` | `step_number`, `step_name`, `clinic_location`, `specialty`, `preferred_date`, `booking_id` | Funnel Exploration (Step 3 = conversion); **primary conversion event**; GA4 Conversions report |
| `call_now_click` | Click trigger (Click Classes / element visibility) on `.call-now-btn` | `page_location`, `page_type` (homepage/clinic/landing), `clinic_location` (if applicable) | Engagement report; Audience: "High-intent — Call Clickers" |
| `whatsapp_click` | Click trigger on WhatsApp widget element (Just Links / Click trigger, matches `wa.me`) | `page_location`, `page_type`, `widget_position` | Engagement report; remarketing audience for chat-intent users |
| `patient_guide_download` | Custom Event trigger, fired via `dataLayer.push()` on successful gated-form submission (not GTM's native Form Submit — see note below) | `form_name`, `source_page`, `lead_type` (e.g. "guide_download") | GA4 generate_lead-style event; secondary conversion; Audience: "Guide Downloaders" (nurture) |
| `clinic_page_view` | Page View trigger, condition: Page Path contains `/clinics/` | `clinic_name`, `clinic_city`, `page_path` | Pages & Screens report; per-city remarketing audiences (9 clinics) |
| `blog_scroll_depth` | Built-in GTM Scroll Depth trigger, vertical thresholds 25/50/75/90% | `percent_scrolled`, `article_title`, `article_category` | Engagement report; Audience: "Engaged Readers" (75%+ scroll) for content remarketing |

**Note on `patient_guide_download`:** don't push the actual name/phone values into the dataLayer — only booleans/flags (e.g. `form_completed: true`). PII shouldn't sit in the dataLayer or flow into GA4.

---

## 2. Booking Form (3-step) — Funnel Drop-off Tracking

### Why this needs a developer, not just GTM configuration
GTM's native triggers (Form Submit, Click, Page View) work when the DOM changes in a way GTM can observe, or a new page loads. A multi-step booking form usually doesn't reload the page between steps — it swaps visible sections client-side. GTM has no way to know a "step" happened unless something tells it to. That "something" is a `dataLayer.push()` fired by the front-end code at the exact moment a step transition completes.

**So: the front-end developer writes the dataLayer push, not GTM.** GTM's job is only to listen for it via a Custom Event trigger and forward it to GA4.

### What I'd send the dev team (brief for Step 2, as an example)
- **When to fire:** immediately after the "Next" button handler validates Step 2's fields (name/phone/date) successfully — *before* rendering Step 3, and only once per completion (guard against firing again if the user navigates back then forward).
- **What to fire:**
```json
{
  "event": "booking_step_complete",
  "step_number": 2,
  "step_name": "contact_details_entered",
  "clinic_location": "{{clinic name}}",
  "specialty": "{{specialty selected}}",
  "preferred_date": "{{preferred date}}"
}
```
- **Implementation note for dev:** always guard the array (`window.dataLayer = window.dataLayer || []`) before pushing, and dedupe on step re-entry (e.g. a flag in component state) so back/forward navigation doesn't double-fire the event and inflate funnel counts.

### Full dataLayer push set for all 3 steps

**Step 1 — Location + Specialty selected**
```json
{
  "event": "booking_step_complete",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "{{clinic name}}",
  "specialty": "{{specialty selected}}"
}
```

**Step 2 — Contact details entered**
```json
{
  "event": "booking_step_complete",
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
  "event": "booking_step_complete",
  "step_number": 3,
  "step_name": "booking_confirmed",
  "clinic_location": "{{clinic name}}",
  "specialty": "{{specialty selected}}",
  "preferred_date": "{{preferred date}}",
  "booking_id": "{{booking confirmation id}}"
}
```

### GTM configuration
1. **Trigger:** one Custom Event trigger, "Event name equals `booking_step_complete`."
2. **Variables:** Data Layer Variables for `step_number`, `step_name`, `clinic_location`, `specialty`, `preferred_date`, `booking_id`.
3. **Tag:** single GA4 Event tag, Event Name = `{{DLV - step_name}}` (or a fixed `booking_step_complete` with `step_number` as a parameter — either works, but keep it consistent since it determines how the funnel is built in GA4). Map all Data Layer Variables as event parameters.
4. **GA4 side:** register `step_number` as a custom dimension so it's usable as a funnel breakdown/filter.

### Surfacing step-level drop-off in GA4
Build a **Funnel Exploration** with 3 open funnel steps, each defined as:
- Step 1: `event_name = booking_step_complete` AND `step_number = 1`
- Step 2: `event_name = booking_step_complete` AND `step_number = 2`
- Step 3: `event_name = booking_step_complete` AND `step_number = 3`

Set the funnel to "Open funnel" (since users can land on the site anywhere, not necessarily via step 1) and turn on "Show elapsed time" to see if drop-off correlates with time spent per step. This directly shows what % continues from step 1→2 and 2→3, which is the number the performance marketing team needs before spending on paid traffic against a 2.1% conversion rate.

---

## 3. Conversion Action to Import into Google Ads

**Import `booking_step_complete` where `step_number = 3` (i.e., `booking_confirmed`) as the primary conversion.**

**Why this one, and not the others:**
- `patient_guide_download` is a real signal but a micro-conversion — it indicates research intent, not booking intent. Importing it as *the* conversion would let Google Ads optimize toward cheap guide downloads instead of actual appointments, which would look good on volume but do nothing for the 2.1% booking conversion problem.
- `call_now_click` is high-intent but unverified — a click on a `tel:` or call button doesn't confirm a call happened or led to a booking, so optimizing spend against it without call tracking risks paying for clicks that never convert.
- `booking_step_complete` (step 3) is the only event that reflects a completed, confirmed appointment — the actual business outcome Namoza is being measured on. It's the cleanest, least noisy signal for Google Ads' bidding algorithms to optimize toward.

The other events (guide download, call click) are still useful in GA4 as **secondary conversions / audiences** for remarketing and mid-funnel analysis — they just shouldn't be the one imported as the primary optimization signal in Google Ads.
