# AI-Powered Lead Intake & Qualification System

An intelligent business automation project built using **n8n, Google Gemini and Google Sheets** to automate lead collection, qualification, scoring and CRM management.

## Overview

Businesses often spend valuable time manually reviewing incoming leads, understanding customer requirements and deciding which opportunities deserve priority.

I built this project to explore how AI and workflow automation can simplify this process by automatically analyzing incoming leads and organizing them based on their business potential.

## Workflow Architecture

```text
Webhook
   ↓
Data Processing
   ↓
Email Validation
   ↓
AI Agent (Google Gemini)
   ↓
Lead Scoring & Classification
   ↓
JavaScript Processing
   ↓
Google Sheets CRM
```

## Key Features

- Automated lead collection through Webhooks.
- Structured lead data processing.
- Email validation.
- AI-powered lead qualification using Google Gemini.
- Automatic lead scoring (0–100).
- Lead classification: Hot, Warm and Cold.
- Priority assignment: High, Medium and Low.
- Automatic CRM storage using Google Sheets.
- Duplicate lead handling using email matching.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini | AI lead qualification |
| Google Sheets | CRM and data storage |
| JavaScript | AI response processing |
| Webhooks | Lead intake |
| Google Cloud | API and OAuth configuration |

## Project Screenshots

### Complete Workflow

![Workflow Overview](screenshots/Screenshot%202026-12-08%20180815.png)

### AI Lead Qualification

![AI Qualification](screenshots/Screenshot%202026-12-08%20182050.png)

### Google Sheets CRM

![CRM Dashboard](screenshots/Screenshot%202026-12-08%20182128.png)

## Example AI Output

```json
{
  "lead_score": 85,
  "lead_category": "Hot",
  "priority": "High",
  "reason": "The lead has a clear business requirement and strong commercial potential."
}
```

## Setup Instructions

1. Clone this repository.
2. Import `workflow/WF01_Lead_Intake_System.json` into your n8n instance.
3. Configure your Google Gemini API credentials.
4. Configure Google Sheets OAuth credentials.
5. Connect your Google Spreadsheet.
6. Test the workflow using sample lead data.
7. Activate the workflow.

**Note:** API keys, OAuth credentials and personal data are not included in this repository. Configure your own credentials before running the workflow.

## Future Improvements

- Automated email responses.
- Telegram notifications for high-priority leads.
- Google Calendar meeting scheduling.
- AI-powered proposal generation.
- Automated follow-up system.
- Lead analytics dashboard.

## About Me

I'm **Yuvaraj D**, a third-year B.Tech student specializing in Artificial Intelligence and Data Science.

I'm passionate about building practical AI solutions, intelligent automation systems and AI-powered business workflows.

I built this project to explore how AI agents can move beyond simple conversations and become part of real-world business operations.

**GitHub:** [Yuvaraj471](https://github.com/Yuvaraj471)

---

*Built with curiosity and a passion for AI & Automation.*
