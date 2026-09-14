# Setup & Credential Guide: n8n Speed-to-Lead Instant Response & AI Scoring Workflow

This document details all required API keys, environment variables, and authentication configurations needed to run this n8n automation.

## 🗝️ Required Credentials

| Service / API | Environment Variable / Credential Name | Description |
| :--- | :--- | :--- |
| **TWILIO** | `TWILIO_ACCOUNT_SID` | Twilio Account SID for immediate SMS. |
| **TWILIO** | `TWILIO_AUTH_TOKEN` | Twilio Auth Token. |
| **OPENAI** | `OPENAI_API_KEY` | OpenAI key for lead scoring and intent analysis. |
| **HUBSPOT** | `HUBSPOT_ACCESS_TOKEN` | HubSpot Token for CRM deal & contact creation. |
| **SLACK** | `SLACK_BOT_TOKEN` | Slack Token for VIP lead notification. |

---

## ⚙️ Step-by-Step Configuration

1. **Create API Keys**: Obtain credentials for each service listed above.
2. **Add Credentials in n8n**:
   - Go to **Credentials** in n8n.
   - Add new credentials matching the service types.
3. **Testing**:
   - Execute each node individually to verify payload responses.
   - Trigger the workflow via test payload.
