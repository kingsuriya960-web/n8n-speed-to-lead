# n8n Speed-to-Lead Instant Response & AI Scoring Workflow

![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-412991?style=for-the-badge&logo=openai&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Production-Ready-brightgreen?style=for-the-badge)

## 📌 Overview & Business Value
Sub-60-second automated lead engagement pipeline featuring parallel processing for immediate SMS dispatch via Twilio and instant ICP lead scoring using GPT-4o with automated HubSpot record creation.

### 💡 Primary Use Case
> **Inbound sales teams needing sub-minute lead response rates to increase contact rates by 391%.**

## 🎬 Demo

[**Watch the 67-second walkthrough**](./demo/walkthrough.mp4) — a lead runs through the whole workflow, step by step.

<video src="./demo/walkthrough.mp4" controls width="100%"></video>

The video follows one lead through the real workflow JSON in this repo. You watch the payload
move from the webhook through normalisation, split into the two parallel branches (Twilio SMS
and GPT-4o scoring), land in HubSpot, pass the Tier-A check, and reach a rep in Slack — each
node reporting what it actually produced.


---

## ⚡ Workflow Visual Architecture
```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1100 180" width="100%">
    <defs>
      <linearGradient id="bg" x1="0%" y1="0%" x2="100%" y2="100%">
        <stop offset="0%" stop-color="#0f172a"/>
        <stop offset="100%" stop-color="#1e293b"/>
      </linearGradient>
      <marker id="arrow" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 0 0 L 10 5 L 0 10 z" fill="#64748b"/>
      </marker>
    </defs>
    <rect width="100%" height="100%" fill="url(#bg)" rx="12"/>
    <text x="20" y="35" fill="#38bdf8" font-family="sans-serif" font-size="16" font-weight="bold">n8n Speed-to-Lead Instant Response & AI Scoring Workflow</text>
    
      <g transform="translate(50, 80)">
        <rect width="120" height="50" rx="8" fill="#1e293b" stroke="#3b82f6" stroke-width="2"/>
        <text x="60" y="28" fill="#f8fafc" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">Webform Webhook</text>
      </g>
      <path d="M 170 105 L 190 105" stroke="#64748b" stroke-width="2" marker-end="url(#arrow)"/>
    
      <g transform="translate(190, 80)">
        <rect width="120" height="50" rx="8" fill="#1e293b" stroke="#3b82f6" stroke-width="2"/>
        <text x="60" y="28" fill="#f8fafc" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">Lead Normalizer</text>
      </g>
      <path d="M 310 105 L 330 105" stroke="#64748b" stroke-width="2" marker-end="url(#arrow)"/>
    
      <g transform="translate(330, 80)">
        <rect width="120" height="50" rx="8" fill="#1e293b" stroke="#3b82f6" stroke-width="2"/>
        <text x="60" y="28" fill="#f8fafc" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">Parallel Router</text>
      </g>
      <path d="M 450 105 L 470 105" stroke="#64748b" stroke-width="2" marker-end="url(#arrow)"/>
    
      <g transform="translate(470, 80)">
        <rect width="120" height="50" rx="8" fill="#1e293b" stroke="#3b82f6" stroke-width="2"/>
        <text x="60" y="28" fill="#f8fafc" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">Twilio SMS</text>
      </g>
      <path d="M 590 105 L 610 105" stroke="#64748b" stroke-width="2" marker-end="url(#arrow)"/>
    
      <g transform="translate(610, 80)">
        <rect width="120" height="50" rx="8" fill="#1e293b" stroke="#3b82f6" stroke-width="2"/>
        <text x="60" y="28" fill="#f8fafc" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">GPT-4o Scoring</text>
      </g>
      <path d="M 730 105 L 750 105" stroke="#64748b" stroke-width="2" marker-end="url(#arrow)"/>
    
      <g transform="translate(750, 80)">
        <rect width="120" height="50" rx="8" fill="#1e293b" stroke="#3b82f6" stroke-width="2"/>
        <text x="60" y="28" fill="#f8fafc" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">HubSpot CRM</text>
      </g>
      <path d="M 870 105 L 890 105" stroke="#64748b" stroke-width="2" marker-end="url(#arrow)"/>
    
      <g transform="translate(890, 80)">
        <rect width="120" height="50" rx="8" fill="#1e293b" stroke="#3b82f6" stroke-width="2"/>
        <text x="60" y="28" fill="#f8fafc" font-family="sans-serif" font-size="11" font-weight="bold" text-anchor="middle">Slack VIP Alert</text>
      </g>
      
    
  </svg>
```

---

## 🛠️ Architecture & Node Breakdown

| Node Name | Node Type | Function & Logic |
| :--- | :--- | :--- |
| **Webform Webhook** | `n8n-nodes-base.webhook` | Webform Webhook execution step in sequence. |
| **Lead Normalizer** | `n8n-nodes-base.code` | Lead Normalizer execution step in sequence. |
| **Parallel Router** | `n8n-nodes-base.noOp` | Parallel Router execution step in sequence. |
| **Twilio SMS** | `n8n-nodes-base.twilio` | Twilio SMS execution step in sequence. |
| **GPT-4o Scoring** | `n8n-nodes-base.openAi` | GPT-4o Scoring execution step in sequence. |
| **HubSpot CRM** | `n8n-nodes-base.hubspot` | HubSpot CRM execution step in sequence. |
| **Slack VIP Alert** | `n8n-nodes-base.if` | Slack VIP Alert execution step in sequence. |

---

## 🚀 Quick Setup & n8n Import Instructions

1. **Prerequisites**: Ensure you have a running **n8n instance** (cloud or self-hosted).
2. **Import Workflow**:
   - Open your n8n canvas dashboard.
   - Click **Workflows** → **Import from File**.
   - Select `workflows/speed-to-lead.json`.
3. **Configure Credentials**:
   - Open `SETUP.md` to view required API keys and OAuth setups.
   - Bind your credentials to the corresponding nodes.
4. **Activate**:
   - Set the workflow state toggle to **Active**.

---

## 📄 License
This repository is released under the **MIT License**.
