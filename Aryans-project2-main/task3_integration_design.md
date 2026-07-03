# Task 3 - Integration Design

## End-to-End Architecture

To ensure data integrity and avoid HubSpot's default email-based deduplication issues, I would architect this using a custom middleware, specifically a serverless function (like Cloudflare Workers or AWS Lambda) or a robust iPaaS like Make.com acting as a webhook receiver. A native HubSpot form embed cannot be used here because it fundamentally relies on email for deduplication; without an email field, it will either fail or create duplicate records for the same phone number.

**The Flow:**
1. **Frontend Submission:** The user submits the HTML form. The JavaScript intercepts the submit event and does two things simultaneously:
   - **Client-side (Google Ads):** Fires the `window.dataLayer.push({event: 'consultation_form_submitted'})`. GTM listens to this and triggers the Google Ads Conversion tag in the browser.
   - **Server-side (CRM & WA):** Sends a POST request with the form data (Name, Phone, and a hidden/inferred Clinic Preference based on the landing page URL) to our custom Webhook URL (Make.com or Serverless Function).
2. **Middleware (HubSpot API):** The middleware receives the payload and makes a GET request to the HubSpot Search API querying for contacts by the `phone` property.
   - *If found:* It makes a PATCH request to update the existing contact's Lead Status, Clinic Preference, and Source.
   - *If not found:* It makes a POST request to create a new contact with the provided details.
3. **Middleware (Karix API):** Immediately after the HubSpot API call resolves, the middleware makes a POST request to the Karix WhatsApp Business API to dispatch the confirmation template message to the patient's phone number.

## Biggest Failure Point & Fallback

**Failure Point:** The single biggest failure point is the middleware failing (due to downtime, timeouts, or HubSpot API rate limits/outages). Because this is a static HTML page without a backend database, if the POST request fails, the lead data is entirely lost.

**Fallback:** To prevent lead loss, I would implement a dual-write fallback. In the frontend JS, immediately before calling our primary webhook, we can silently submit the data to a hidden Google Form endpoint or a lightweight Zapier webhook specifically designed just to dump raw data into a Google Sheet. This acts as an immutable, append-only backup ledger. Alternatively, if using Make.com, we configure an "Error handler" route that catches API timeouts and stores the payload in a Make Data Store or Google Sheet for manual review and reprocessing.

## WhatsApp 2-Minute SLA

**What could break it:**
1. **API Latency / Rate Limits:** HubSpot API might respond slowly, delaying the subsequent Karix API call if they are chained synchronously.
2. **Karix Queueing:** Karix itself might experience high load and queue the message on their end.
3. **User Connectivity:** The user's phone might be disconnected from the internet, meaning the message is "sent" but not "delivered."

**How to monitor it:**
We should decouple the Karix API call from the HubSpot API call in the middleware by running them asynchronously (e.g., `Promise.all` in Node.js) so CRM delays don't block the message. To monitor the SLA, we must set up a webhook endpoint to receive Delivery Receipts from Karix. We can log the timestamp of the form submission and the timestamp of the Karix delivery receipt into a monitoring tool (like Datadog) or a reporting database. If `Delivery Time - Submit Time > 120 seconds`, it triggers an alert to the Martech team on Slack.
