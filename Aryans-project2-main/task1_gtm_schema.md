# Task 1 - GTM Event Schema

## 1. GTM Event Schema Table

| Event Name | Trigger Type | Key Parameters (min 3) | GA4 Report or Audience |
| :--- | :--- | :--- | :--- |
| `booking_step_complete` | Custom Event (`booking_step_complete`) | `step_number`, `step_name`, `clinic_location`, `specialty` | Events Report, Funnel Exploration / Audience: "Booking Funnel Drop-offs" |
| `booking_complete` (or `generate_lead`) | Custom Event (`booking_complete`) | `clinic_location`, `specialty`, `preferred_date` | Conversions Report / Audience: "Confirmed Appointments" |
| `click_call_now` | Click - Just Links (Regex match on `tel:`) | `page_location`, `button_text`, `clinic_location` (if applicable) | Events Report / Audience: "High Intent Callers" |
| `click_whatsapp_chat` | Click - Just Links (Regex match on `wa.me`) | `page_location`, `button_location`, `clinic_location` | Events Report / Audience: "WhatsApp Engagers" |
| `download_patient_guide` | Custom Event or Form Submission (successful submission of guide form) | `guide_name`, `page_location`, `form_id` | Events Report / Audience: "Guide Downloaders" |
| `view_clinic_location` | Page View (Page URL contains `/clinic-locations/`) | `clinic_location`, `page_location`, `referrer` | Pages and screens report / Audience: "Local Clinic Viewers" |
| `scroll_blog_article` | Scroll Depth (Thresholds: 25%, 50%, 75%, 90%) | `percent_scrolled`, `page_title`, `article_category` | Engagement -> Events Report / Audience: "Highly Engaged Readers" |

## 2. 3-Step Booking Form Tracking

**Funnel Drop-off Tracking Strategy:**
Since GTM cannot natively track multi-step form interactions without page reloads, we rely on the front-end developer to push custom events to the `dataLayer` at each step completion.
We will set up a GA4 Funnel Exploration with three steps matching the custom events.

**GTM Triggers:**
- **Step 1 Trigger:** Custom Event trigger where Event name equals `booking_step_complete` and Event Parameter `step_number` equals `1`.
- **Step 2 Trigger:** Custom Event trigger where Event name equals `booking_step_complete` and Event Parameter `step_number` equals `2`.
- **Step 3 (Success) Trigger:** Custom Event trigger where Event name equals `booking_complete`.

**dataLayer JSON Pushes — Who writes this code?**

> **The front-end developer writes these dataLayer pushes directly into the site's JavaScript — not GTM.**
>
> GTM cannot natively detect when a user moves from Step 1 to Step 2 of a multi-step form. GTM is a tag *container* — it reads from the dataLayer; it does not write to it. Without these custom pushes from the dev team, GTM has no signal to fire on.
>
> **How I would brief the dev team to implement Step 2:**  
> "On the event that the user successfully completes Step 2 of the booking form (after validation passes and the next screen renders), execute `window.dataLayer.push()` with the exact JSON payload below. No page reload happens — this is a client-side push only. GTM will pick it up automatically via a Custom Event trigger configured to listen for `event = 'booking_step_complete'`."


*Step 1: Select clinic location + specialty*
```json
{
  "event": "booking_step_complete",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "{{clinic name}}",
  "specialty": "{{specialty selected}}"
}
```

*Step 2: Enter name/phone/preferred date*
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

*Step 3: Confirm booking*
```json
{
  "event": "booking_complete",
  "step_number": 3,
  "step_name": "booking_confirmed",
  "clinic_location": "{{clinic name}}",
  "specialty": "{{specialty selected}}",
  "preferred_date": "{{preferred date}}"
}
```

**Surfacing Drop-offs in GA4 Funnel Exploration:**
1. Go to Explore -> Funnel Exploration in GA4.
2. Define the steps in the funnel using the events and parameters we created.
   - **Step 1:** Event is `booking_step_complete` AND `step_number` is exactly `1`.
   - **Step 2:** Event is `booking_step_complete` AND `step_number` is exactly `2`.
   - **Step 3:** Event is `booking_complete`.
3. This report will visually display the completion rate and abandonment rate at each exact step, allowing the marketing team to see where users are dropping off (e.g., if step 2 form fields are too intrusive).

## 3. Google Ads Conversion Action

**Action to Import:** `booking_complete` (Step 3 completion).

**Why:**
We should only import the final `booking_complete` event as a primary conversion action in Google Ads. Importing intermediate steps (like `booking_step_complete`) or lower-intent actions (like `view_clinic_location`) as primary conversions would feed the Google Ads algorithm with "false positives," causing it to optimize for people who start the form but don't finish, rather than people who actually book an appointment. 
The goal of the performance campaign is to drive actual consultations, so the bidding algorithm needs the strongest signal of a completed booking to find similar high-intent users.
