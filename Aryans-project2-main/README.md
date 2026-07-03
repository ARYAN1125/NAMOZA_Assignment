# OrthoNow — Namoza Developer Assignment

**Candidate:** Aryan  
**Role:** Developer - Position 1 (Client Web + Martech)  
**Submission:** GitHub repo + Loom walkthrough

---

## Repository Structure

```
├── index.html              # Task 2 — Landing page (single self-contained file)
├── task1_gtm_schema.md     # Task 1 — GTM Event Schema
├── README.md               # Task 3 — Integration Design (this file)
└── pagespeed_screenshot.png # Task 2 — PageSpeed Insights Mobile 90+ score
```

---

## Task 3 — Integration Design

### Architecture (end-to-end)

The right tool here is **Make.com acting as a middleware webhook receiver** — not a native HubSpot form embed and not a direct API call from the browser.

Here is why and how:

**Why not native HubSpot embed?**  
HubSpot's default contact deduplication is keyed on **email address**, not phone number. This landing page collects Name + Phone only (no email). If two patients submit with the same phone number but different names, a native embed will create two separate contact records with no way to merge them. In Indian healthcare lead gen, this is the standard scenario — email is rarely collected at the first touchpoint.

**The chosen architecture:**

1. **Frontend → Make.com webhook (POST)**  
   On form submit, the JavaScript fires two things simultaneously:  
   - A `window.dataLayer.push({event: 'consultation_form_submitted', ...})` — picked up by GTM, which fires the **Google Ads Conversion tag** client-side in the browser. This is the fastest and most reliable path for the Google Ads signal.  
   - A `fetch()` POST request to a Make.com scenario webhook URL, carrying `{ name, phone, source: 'Google Ads - Consultation Landing Page', lead_status: 'New Enquiry' }`.

2. **Make.com → HubSpot Contacts API (search first, then upsert)**  
   The Make.com scenario's first module runs an **HTTP POST to the HubSpot Search API** (`/crm/v3/objects/contacts/search`) with `filterGroups` querying the `phone` property. This is the only reliable way to deduplicate on phone number because HubSpot's native deduplication does not cover phone.  
   - *Match found:* PATCH the existing contact to update `lead_status`, `clinic_preference`, and `source`.  
   - *No match:* POST to create a new contact with all five properties.

3. **Make.com → Karix WhatsApp Business API (parallel, not sequential)**  
   The Karix API call runs in a parallel branch in Make.com — it does **not** wait for the HubSpot step to complete. This is critical for the 2-minute SLA: chaining the calls sequentially means a slow HubSpot API response (rate limits, latency) directly delays the WhatsApp message.

### Biggest Failure Point and Fallback

The single biggest failure point is **the Make.com scenario failing** (timeout, downtime, or HubSpot API rate limit) after the patient has already seen the "Request Received" screen. The lead is lost with no record.

Fallback: Before the primary `fetch()` to Make.com, the JS fires a silent secondary `fetch()` to a **Zapier webhook** that appends the raw payload to a Google Sheet. This sheet acts as an immutable backup ledger. If Make.com fails, the ops team processes the Google Sheet entries manually. In Make.com itself, I configure an Error Handler route that catches any module failure and stores the payload in a Make Data Store for automated retry.

### WhatsApp 2-Minute SLA

**What could break it:**
1. HubSpot API latency blocking the Karix call (mitigated by parallel branching above).
2. Karix message queuing under load on their end.
3. Patient's phone offline — message is "sent" by Karix but "delivered" later.

**How to monitor it:**  
Karix supports **Delivery Receipt webhooks**. I configure a second Make.com scenario that receives the delivery receipt event and logs `{ phone, submit_timestamp, delivered_timestamp }` to a Google Sheet or a Datadog custom metric. A Make.com schedule trigger checks this sheet every 5 minutes; if `delivered_timestamp - submit_timestamp > 120s` for any record, it posts an alert to the Martech Slack channel. This gives the team real-time visibility into SLA breaches without needing a custom backend.

---

*Word count (Task 3 answer above): ~390 words*
