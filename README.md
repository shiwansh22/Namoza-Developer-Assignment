# Namoza-Developer-Assignment

**Candidate:** Shiwansh Tripathi

This repository contains my submission for the Namoza Developer Assignment.

## Repository Structure

### Task 1 - GTM Event Schema
Location:
```
task-1-gtm-schema/gtm-schema.md
```

Includes:
- Complete GTM event schema
- Booking funnel tracking design
- dataLayer JSON examples
- GA4 Funnel Exploration setup
- Google Ads conversion recommendation

---

### Task 2 - Landing Page Build
Location:
```
task-2-landing-page/
```

Files:
```
index.html
pagespeed-score.png
```

Features:
- Single self-contained HTML file
- HTML, CSS, and Vanilla JavaScript only
- Mobile-responsive design
- Name + Phone consultation form
- GTM dataLayer event on successful form submission
- Thank-you state without page reload
- Lighthouse Mobile Performance Score: 95

---

### Task 3 - Integration Design
Location:
```
task-3-integration-design/integration-design.md
```

Includes:
- End-to-end integration architecture
- HubSpot CRM integration approach
- Phone-number deduplication strategy
- Karix WhatsApp API workflow
- Google Ads conversion tracking flow
- Failure handling and SLA monitoring

---

## GTM Event Demonstration

On successful form submission, the landing page fires:

```javascript
window.dataLayer.push({
  event: 'consultation_form_submitted',
  form_location: 'landing_orthonow_bengaluru_kneeback',
  clinic_campaign: 'get_expert_opinion_bengaluru',
  lead_type: 'consultation_request'
});
```

This event can be captured by Google Tag Manager and forwarded to GA4 and Google Ads.

---

## Deliverables

- Task 1: GTM Event Schema
- Task 2: Landing Page + PageSpeed Screenshot
- Task 3: Integration Design

Thank you for reviewing my submission.
