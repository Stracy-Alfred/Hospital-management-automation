# 🏥 Hospital Management Automation — Deployment Walkthrough

## Pre-Requisites Checklist

| # | Requirement | Status |
|---|---|---|
| 1 | n8n instance running (self-hosted or cloud) | ⬜ |
| 2 | Airtable account with Pro/Enterprise plan | ⬜ |
| 3 | Google Cloud project with Calendar API enabled | ⬜ |
| 4 | Twilio account with WhatsApp sandbox/approved sender | ⬜ |
| 5 | OpenAI API key with GPT-4o access | ⬜ |

---

## Step 1: Airtable Setup

1. Create a new **Airtable Base** called `Hospital Management`
2. Create **5 tables** using the schema in `airtable_schema.json`:
   - `Doctors` — 9 fields
   - `Patients` — 6 fields
   - `Appointments` — 12 fields
   - `LabReports` — 11 fields
   - `AuditLog` — 6 fields
3. Copy your **Base ID** (from the URL: `airtable.com/appXXXXXXXX/...`)
4. Create a **Personal Access Token** at [airtable.com/create/tokens](https://airtable.com/create/tokens) with scopes:
   - `data.records:read`
   - `data.records:write`
   - `schema.bases:read`

> **Add test data:** Create 2-3 doctors, 5-6 patients, and some sample appointments to test with.

---

## Step 2: n8n Credentials Setup

In your n8n instance, go to **Settings → Credentials** and create:

### 2a. Airtable
- **Type:** Airtable Personal Access Token
- **Token:** Your PAT from Step 1
- **Note the credential ID** — replace `AIRTABLE_CREDENTIAL_ID` in all workflow JSONs

### 2b. Google Calendar OAuth2
- Go to [Google Cloud Console](https://console.cloud.google.com)
- Enable **Google Calendar API**
- Create OAuth2 credentials (Web Application type)
- In n8n: **Type:** Google Calendar OAuth2
- Complete the OAuth flow
- **Note the credential ID** — replace `GOOGLE_CALENDAR_CREDENTIAL_ID`

### 2c. Twilio (WhatsApp)
- Create a [Twilio account](https://www.twilio.com)
- Activate the **WhatsApp Sandbox** (or get approved sender)
- In n8n: **Type:** Twilio API
- Enter Account SID + Auth Token
- **Note the credential ID** — replace `TWILIO_CREDENTIAL_ID`
- **Update the `from` phone number** in all WhatsApp nodes (replace `+14155238886` with your Twilio number)

### 2d. OpenAI
- Get API key from [platform.openai.com](https://platform.openai.com/api-keys)
- In n8n: **Type:** OpenAI API
- **Note the credential ID** — replace `OPENAI_CREDENTIAL_ID`

---

## Step 3: Environment Variables

Set these in your n8n environment (`.env` file or n8n Settings):

```env
# Base URL for n8n webhooks (no trailing slash)
N8N_WEBHOOK_BASE_URL=https://your-n8n-instance.com

# Airtable Base ID
AIRTABLE_APP_ID=appXXXXXXXXXXXXXX

# Clinic Manager's WhatsApp number (E.164)
CLINIC_MANAGER_PHONE=+919876543210

# Web Portal URL (for patient links)
WEB_PORTAL_URL=https://your-hospital-portal.com
```

---

## Step 4: Import Workflows

Import each workflow JSON into n8n in this order:

### 4a. WF-4: Delay Ripple-Update (import first — used by WF-1)
1. Open n8n → **Workflows** → **Import from File**
2. Select `wf4_ripple_update.json`
3. Update all credential references
4. **Activate** the workflow
5. Copy the webhook URLs:
   - `POST /webhook/ripple-update`
   - `POST /webhook/delay` (dashboard button)

### 4b. WF-3: AI Vision Verification (import second — used by WF-2)
1. Import `wf3_ai_vision.json`
2. Update credential references
3. **Activate**
4. Copy webhook URL: `POST /webhook/ai-vision-verify`

### 4c. WF-2: Gatekeeper Logic (import third — uses WF-3)
1. Import `wf2_gatekeeper.json`
2. Update credential references
3. Configure Twilio webhook in Twilio console:
   - **When a message comes in:** Point to your n8n webhook URLs
   - `/webhook/whatsapp-patient-media` for media uploads
   - `/webhook/whatsapp-patient-reschedule` for reschedule requests
4. **Activate**

### 4d. WF-1: Shift Availability Check (import last — uses WF-4)
1. Import `wf1_shift_availability.json`
2. Update credential references
3. Configure the **Cron expression** to match your shift times:
   - Default: `30 8,13 * * 1-6` (8:30 AM and 1:30 PM, Mon-Sat)
   - Adjust as needed for your shifts
4. Configure Twilio webhook for doctor replies:
   - `/webhook/whatsapp-doctor-reply`
5. **Activate**

---

## Step 5: Twilio WhatsApp Routing

In your **Twilio Console → Messaging → WhatsApp Sandbox**:

You need to route incoming WhatsApp messages to the right webhook based on content. Set up a **TwiML App** or **Studio Flow** with this routing logic:

| Message Pattern | Route to Webhook |
|---|---|
| `YES` or `DELAY <N>` | `/webhook/whatsapp-doctor-reply` |
| Media attachment (image/PDF) | `/webhook/whatsapp-patient-media` |
| `RESCHEDULE` or `CHANGE` | `/webhook/whatsapp-patient-reschedule` |

> **Tip:** Use a Twilio Studio Flow to inspect the message body and route accordingly. Alternatively, create a single n8n webhook that routes internally.

---

## Step 6: End-to-End Testing

### Test 1: Shift Availability (WF-1)
1. Add a test doctor with correct phone + Google Calendar ID
2. Create a few appointments for today in Airtable
3. Manually trigger WF-1 in n8n
4. ✅ Verify: WhatsApp message received by doctor
5. Reply **YES** → verify first 3 patients notified
6. Reply **DELAY 15** → verify WF-4 triggers and events shift

### Test 2: Gatekeeper (WF-2)
1. Create an appointment with `GateActive = true`
2. Add a LabReport with `Status = Requested`, `RequestedTestType = CBC`
3. ✅ Verify: Patient receives "upload your report" WhatsApp
4. Send a photo via WhatsApp → verify WF-3 triggers

### Test 3: AI Vision (WF-3)
1. Upload a sample CBC report image
2. ✅ Verify: AI classifies it correctly
3. ✅ Verify: LabReport status updates to `Verified`
4. ✅ Verify: Gatekeeper re-checks and releases the gate

### Test 4: Ripple Update (WF-4)
1. Create a doctor with 5 appointments today
2. `POST /webhook/delay` with `{ "doctorId": "recXXX", "delayMinutes": 20 }`
3. ✅ Verify: All 5 Google Calendar events shifted by 20 min
4. ✅ Verify: All 5 patients receive WhatsApp notifications
5. ✅ Verify: Doctor gets summary confirmation

### Test 5: Patient Reschedule
1. Send `RESCHEDULE` from a patient's WhatsApp number
2. ✅ Verify: System finds green slot, deletes old event, creates new
3. ✅ Verify: Both patient and doctor notified

---

## Credential ID Replacement Quick Reference

Run find-and-replace across all 4 workflow JSONs:

| Placeholder | Replace With |
|---|---|
| `AIRTABLE_CREDENTIAL_ID` | Your Airtable credential ID from n8n |
| `GOOGLE_CALENDAR_CREDENTIAL_ID` | Your Google Calendar credential ID from n8n |
| `TWILIO_CREDENTIAL_ID` | Your Twilio credential ID from n8n |
| `OPENAI_CREDENTIAL_ID` | Your OpenAI credential ID from n8n |

---

## File Manifest

```
hospital-automation/
├── airtable_schema.json          # Airtable schema (5 tables, all fields)
├── wf1_shift_availability.json   # WF-1: Shift-Start + First-3 batch alert
├── wf2_gatekeeper.json           # WF-2: Gate logic + Upload + Reschedule
├── wf3_ai_vision.json            # WF-3: GPT-4o Vision document verification
├── wf4_ripple_update.json        # WF-4: Delay ripple + Dashboard button
└── walkthrough.md                # This file
```

---

## Troubleshooting

| Issue | Solution |
|---|---|
| WhatsApp messages not received | Check Twilio webhook URL matches n8n webhook; ensure sandbox is active |
| Google Calendar events not updating | Verify OAuth2 token hasn't expired; re-authenticate in n8n |
| AI Vision returns "Error" | Check OpenAI API key has GPT-4o access; verify image URL is publicly accessible |
| Airtable formula errors | Ensure field names match exactly (case-sensitive) |
| Cron not firing | Check n8n timezone settings match your local timezone |
| Webhook URLs return 404 | Workflows must be **Active** for webhooks to register |
