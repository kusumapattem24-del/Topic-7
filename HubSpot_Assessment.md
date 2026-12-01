# HubSpot Integration Assessment
Lesson 5 | CRM Contact & Deal Pipeline Automation

## 1. Overview and objective
The Multi-Stage Deal Progression Flow is designed to receive lead data through n8n, authenticate with HubSpot CRM, find or create a contact, create and associate a sales deal, move the deal to Closed Won and send an onboarding notification. This document describes the target implementation and acceptance tests; it is not a certificate of successful execution.

## 2. Environment and setup
- Create a HubSpot developer test account and private app named CRMConnector.
- Grant crm.objects.contacts.read, crm.objects.contacts.write, crm.objects.deals.read and crm.objects.deals.write.
- Create the numeric contact property Lead Score Priority (internal name: lead_score_priority).
- Store the private app token in an n8n Header Auth credential: Authorization = Bearer <TOKEN>. Use Content-Type: application/json for JSON requests.
- Configure a public HTTPS POST webhook with authentication. Activate the workflow before using its production URL.
- Configure an email or messaging credential and an authorized onboarding recipient. Email is the proposed notification channel.
- Never commit tokens, credentials or real customer information to GitHub. Use HUBSPOT_TOKEN as a documented environment variable placeholder, or an n8n credential instead.

## 3. Workflow architecture
Webhook POST -> Validate lead -> Search contact by email -> IF contact exists: reuse ID; otherwise create contact -> Merge contact ID -> Retrieve pipeline stages -> Create deal -> Associate contact -> Verify association -> Update deal to Closed Won -> Verify stage -> Send onboarding notification -> Return result.

Validate required email, first name, last name, deal name and nonnegative numeric amount. Validate lead score if supplied. Reject malformed input with HTTP 400 before CRM writes. Preserve the normalized input and IDs across nodes using named node references. Only send the notification after the final stage is verified.

## 4. Sample webhook payload
```json
{
  "email": "john.doe@example.com",
  "firstname": "John",
  "lastname": "Doe",
  "phone": "+15559876543",
  "lead_score_priority": 85,
  "dealname": "Enterprise License Sale",
  "amount": 15000
}
```

## 5. API operations and mapping
Base URL: https://api.hubapi.com
- Authentication test: GET /crm/v3/objects/contacts?limit=1 (expect 200).
- Search: POST /crm/v3/objects/contacts/search. Use filterGroups with an email EQ filter. Reuse results[0].id if exactly one match exists; create a contact if none exists. Handle multiple matches explicitly.
- Create contact: POST /crm/v3/objects/contacts. Map email, firstname, lastname, phone and lead_score_priority into properties. Capture returned id (expect 201).
- Retrieve stages: GET /crm/v3/pipelines/deals. Select the intended pipeline and initial and Closed Won stage IDs from results. Default IDs are examples, not guaranteed for custom pipelines.
- Create deal: POST /crm/v3/objects/deals. Map dealname, amount, pipeline and dealstage into properties. Capture returned deal id (expect 201).
- Associate: PUT /crm/v4/objects/deals/{dealId}/associations/default/contacts/{contactId}. No request body required. Verify via GET /crm/v4/objects/deals/{dealId}/associations/contacts and check the contact ID.
- Progress: PATCH /crm/v3/objects/deals/{dealId} with properties.dealstage set to the actual Closed Won stage ID. Expect 200.
- Verify: GET /crm/v3/objects/deals/{dealId}?properties=dealstage,dealname,amount,pipeline. Compare returned stage with the target before notification.

## 6. Sample API bodies
Contact search:
```json
{"filterGroups":[{"filters":[{"propertyName":"email","operator":"EQ","value":"john.doe@example.com"}]}],"properties":["email","firstname","lastname"]}
```
Deal creation (default pipeline example):
```json
{"properties":{"dealname":"Enterprise License Sale","amount":"15000","pipeline":"default","dealstage":"appointmentscheduled"}}
```
Stage update (default example):
```json
{"properties":{"dealstage":"closedwon"}}
```

## 7. Onboarding notification
Proposed email subject: Onboarding initiated - Enterprise License Sale.
Example message: John Doe's Enterprise License Sale has reached Closed Won. Deal amount: 15000 (CRM currency). Contact email: john.doe@example.com. Include the actual contact ID and deal ID from the workflow. Send to the configured onboarding team and capture delivery status. A generated message alone is not proof of delivery.

## 8. Test plan and evidence
All tests below require live evidence; no passing result is asserted here.
- T01 Authentication: valid token returns 200; invalid token is rejected.
- T02 Payload validation: missing email or invalid amount returns 400 with no CRM writes.
- T03 New contact: unique test email creates one contact and returns its ID.
- T04 Existing contact: repeat email reuses the existing ID without duplicate contact creation.
- T05 Deal and association: deal created in initial stage and linked contact visible in CRM.
- T06 Progression: PATCH succeeds and GET confirms Closed Won.
- T07 Notification: onboarding message sent only after verified Closed Won; capture delivery evidence.
- T08 Failure handling: failed association or stage update prevents notification.
- T09 End-to-end: submit a valid webhook request and capture n8n execution, CRM records and notification evidence.

## 9. Challenges, resolutions and limitations
Observed issue: pipeline selection received HTML rather than the expected JSON and raised Default sales pipeline not found. Corrective action: use the api.hubapi.com endpoint with valid bearer authentication; verify the response in Postman. Fixed default stage IDs were suggested as a temporary workaround, but must be confirmed against the sandbox. Resolution is not yet verified.
The earlier manual workflow does not demonstrate webhook intake, conditional contact creation or onboarding delivery. These are additional requirements of the assessment and must be implemented and tested. Repeated requests may create duplicate deals; a production implementation should use a durable request ID and idempotency tracking. Handle contact creation conflicts by re-querying the email. Retry transient 429/5xx failures with bounded backoff and respect Retry-After; do not blindly retry non-idempotent writes. Restrict webhook access and redact secrets in logs. Automatic Closed Won updates are intended for authorized sandbox testing; production use requires a genuine approved sales event.

## 10. Submission checklist
- [ ] Verify developer account, private app, scopes, custom property and authentication.
- [ ] Verify webhook, payload validation, contact search and both contact branches.
- [ ] Verify deal creation, association, stage progression and onboarding notification.
- [ ] Capture successful n8n executions and HubSpot CRM screenshots.
- [ ] Export workflow JSON or Postman collection with secrets removed.
- [ ] Publish README, setup instructions, environment variable placeholders and sample payloads in a public GitHub repository.
- [ ] Record Loom/YouTube demonstration showing all five exercises and final CRM state.
- [ ] Add challenges, resolutions, assumptions, limitations and additional features in LMS description.

GitHub repository: [Insert public URL]

Demonstration video: [Insert Loom or YouTube URL]

Assessment status: live end-to-end verification and submission links pending.
