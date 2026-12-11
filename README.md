 <div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Courier+New&weight=900&size=13&duration=1800&pause=500&color=FF6B00&center=true&vCenter=true&width=650&lines=YUVARAJ471+PRESENTS...;INITIALIZING+LEAD+INTAKE+SYSTEM;AI+POWERED+LEAD+QUALIFICATION;N8N+%2F+GEMINI+%2F+AUTOMATION+ONLINE" />

# `LEADFLOW.AI`

### `AI-POWERED LEAD INTAKE & QUALIFICATION SYSTEM`

[![n8n](https://img.shields.io/badge/WORKFLOW-n8n-FF6B00?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io/)
[![Gemini](https://img.shields.io/badge/AI-GOOGLE_GEMINI-FF6B00?style=for-the-badge&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![Google Sheets](https://img.shields.io/badge/CRM-GOOGLE_SHEETS-FF6B00?style=for-the-badge&logo=googlesheets&logoColor=white)](https://sheets.google.com/)

```text
╔══════════════════════════════════════════════════╗
║                                                  ║
║       [ INTELLIGENT LEAD AUTOMATION CORE ]       ║
║                                                  ║
║   CAPTURE  //  ANALYZE  //  QUALIFY  //  STORE   ║
║                                                  ║
╚══════════════════════════════════════════════════╝
```

**[ LIVE WORKFLOW ]** · **[ SOURCE CODE ](https://github.com/Yuvaraj471)** · **[ DEVELOPER ](https://www.linkedin.com/in/yuvaraj-d-96a105398/)**

`SYSTEM ID: LFA-001` `BUILD: 1.0` `MODE: AI AUTOMATION`

</div>

---

<div align="center">

### `01 // SYSTEM OVERVIEW`

**FROM RAW ENQUIRIES TO QUALIFIED BUSINESS OPPORTUNITIES.**

</div>

Businesses receive enquiries from multiple channels, but manually reviewing every lead, understanding customer requirements, and deciding which opportunities deserve attention can consume valuable time.

**LeadFlow.AI** is an AI-powered lead intake and qualification workflow built using n8n, Google Gemini, and Google Sheets.

The system automatically processes incoming lead information, validates customer details, evaluates business potential, assigns priority levels, and stores qualified leads in a structured CRM spreadsheet.

```text
RAW LEAD
   |
   v
DATA PROCESSING
   |
   v
AI INTELLIGENCE
   |
   v
LEAD QUALIFICATION
   |
   v
AUTOMATED CRM
```

> The objective is simple: reduce manual lead handling and make business enquiries easier to understand, prioritize, and manage.

---

<div align="center">

### `02 // CORE SYSTEM MODULES`

`ONE AUTOMATED WORKFLOW // MULTIPLE INTELLIGENT OPERATIONS`

</div>

| MODULE | SYSTEM COMPONENT | FUNCTION |
|:---:|---|---|
| 01 | Webhook Intake | Receives incoming lead information |
| 02 | Data Processor | Organizes and structures lead data |
| 03 | Email Validator | Checks email information |
| 04 | Gemini AI Agent | Analyzes lead requirements |
| 05 | Qualification Engine | Evaluates business potential |
| 06 | Lead Scoring | Assigns a score from 0–100 |
| 07 | Classification Engine | Categorizes leads as Hot, Warm, or Cold |
| 08 | Priority Manager | Assigns High, Medium, or Low priority |
| 09 | JavaScript Processor | Processes and structures AI output |
| 10 | CRM Integration | Stores lead information in Google Sheets |
| 11 | Duplicate Handler | Uses email matching to handle duplicate leads |

---

<div align="center">

### `03 // WORKFLOW ARCHITECTURE`

`THE AUTOMATION PIPELINE`

</div>

```text
        ┌─────────────────────┐
        │   INCOMING LEAD     │
        └──────────┬──────────┘
                   |
                   v
        ┌─────────────────────┐
        │   WEBHOOK TRIGGER   │
        └──────────┬──────────┘
                   |
                   v
        ┌─────────────────────┐
        │  DATA PROCESSING    │
        └──────────┬──────────┘
                   |
                   v
        ┌─────────────────────┐
        │   EMAIL VALIDATION  │
        └──────────┬──────────┘
                   |
                   v
        ┌─────────────────────┐
        │  GEMINI AI AGENT    │
        └──────────┬──────────┘
                   |
                   v
        ┌─────────────────────┐
        │  LEAD QUALIFICATION │
        └──────────┬──────────┘
                   |
                   v
        ┌─────────────────────┐
        │  SCORING & CATEGORY │
        └──────────┬──────────┘
                   |
                   v
        ┌─────────────────────┐
        │ JAVASCRIPT PROCESS  │
        └──────────┬──────────┘
                   |
                   v
        ┌─────────────────────┐
        │  GOOGLE SHEETS CRM  │
        └─────────────────────┘
```

### Workflow execution

```mermaid
flowchart TD
    A["Incoming Lead"] --> B["Webhook Trigger"]
    B --> C["Data Processing"]
    C --> D["Email Validation"]
    D --> E["Google Gemini AI Agent"]
    E --> F["Lead Scoring & Classification"]
    F --> G["JavaScript Processing"]
    G --> H["Google Sheets CRM"]
```

---

<div align="center">

### `04 // AI INTELLIGENCE ENGINE`

`POWERED BY GOOGLE GEMINI`

</div>

The AI qualification module analyzes incoming lead information and generates structured business insights.

**Core AI responsibilities**

- Understands customer requirements.
- Evaluates the potential value of an enquiry.
- Identifies business relevance.
- Generates a lead score.
- Assigns a lead category.
- Recommends a priority level.
- Provides a short explanation for the qualification decision.

### Lead qualification logic

| SCORE RANGE | CATEGORY | PRIORITY |
|:---:|:---:|:---:|
| 75–100 | HOT | HIGH |
| 50–74 | WARM | MEDIUM |
| 0–49 | COLD | LOW |

*The score represents an AI-generated qualification indicator based on the workflow's configured evaluation logic. It is not a validated probability of conversion.*

---

<div align="center">

### `05 // AUTOMATED CRM`

`EVERY LEAD. STRUCTURED. ORGANIZED. ACCESSIBLE.`

</div>

Google Sheets acts as the CRM storage layer for the workflow.

After qualification, the processed lead information is organized and stored in the connected spreadsheet.

**CRM capabilities**

- Structured lead information.
- Lead score and category.
- Priority assignment.
- Email-based duplicate matching.
- Centralized lead records.
- Easier lead tracking and review.

---

<div align="center">

### `06 // PROJECT VISUALS`

`INSIDE THE AUTOMATION SYSTEM`

</div>

#### A. Complete workflow architecture

![LeadFlow AI Workflow](screenshots/Screenshot%202026-12-08%20180815.png)

#### B. AI-powered lead qualification

![AI Lead Qualification](screenshots/Screenshot%202026-12-08%20182050.png)

#### C. Google Sheets CRM

![Google Sheets CRM](screenshots/Screenshot%202026-12-08%20182128.png)

---

<div align="center">

### `07 // SAMPLE AI OUTPUT`

`STRUCTURED INTELLIGENCE RESPONSE`

</div>

Example qualification response:

```json
{
  "lead_score": 85,
  "lead_category": "Hot",
  "priority": "High",
  "reason": "The lead has a clear business requirement and strong commercial potential."
}
```

The workflow processes the AI response and prepares the resulting lead information for CRM storage.

---

<div align="center">

### `08 // TECHNOLOGY MATRIX`

`THE TOOLS POWERING THE SYSTEM`

</div>

| LAYER | TECHNOLOGY |
|---|---|
| Workflow Automation | n8n |
| Generative AI | Google Gemini |
| CRM & Data Storage | Google Sheets |
| Data Processing | JavaScript |
| Lead Intake | Webhooks |
| API & Authentication | Google Cloud |
| Integration | Google APIs and OAuth |

---

<div align="center">

### `09 // PROJECT STRUCTURE`

`REPOSITORY DIRECTORY`

</div>

```text
LEADFLOW.AI/
│
├── workflow/
│   └── WF01_Lead_Intake_System.json
│
├── screenshots/
│   ├── Screenshot 2026-12-08 180815.png
│   ├── Screenshot 2026-12-08 182050.png
│   └── Screenshot 2026-12-08 182128.png
│
└── README.md
```

*Selected project files shown for readability. Adjust the screenshot filenames if your repository uses different names.*

---

<div align="center">

### `10 // DEPLOYMENT PROTOCOL`

`INITIALIZE THE AUTOMATION WORKFLOW`

</div>

**STEP 01 — Clone the repository**

```bash
git clone YOUR_REPOSITORY_URL
cd YOUR_REPOSITORY_FOLDER
```

**STEP 02 — Open n8n**

Start your n8n instance and open the workflow editor.

**STEP 03 — Import the workflow**

Import the workflow JSON file:

```text
workflow/WF01_Lead_Intake_System.json
```

**STEP 04 — Configure Google Gemini**

- Add your Google Gemini API credentials.
- Select the configured Gemini model.
- Verify that the AI Agent can process incoming lead information.

**STEP 05 — Configure Google Sheets**

- Connect your Google account through OAuth.
- Select your target spreadsheet.
- Map the required CRM columns.

**STEP 06 — Test the workflow**

Send sample lead information to the configured webhook and verify the qualification output and CRM record.

**STEP 07 — Activate the workflow**

After testing the integrations, activate the workflow in n8n.

```text
[ BOOT SEQUENCE ]

> LOADING N8N WORKFLOW          [READY]
> CONNECTING WEBHOOK            [READY]
> INITIALIZING GEMINI AI        [CONFIG REQUIRED]
> VALIDATING GOOGLE SHEETS      [CONFIG REQUIRED]
> LOADING QUALIFICATION ENGINE  [READY]
> ACTIVATING CRM PIPELINE       [READY]

> LEADFLOW.AI INITIALIZATION COMPLETE
```

*The boot sequence is a visual representation of the setup process, not a live system status monitor.*

---

<div align="center">

### `11 // SECURITY PROTOCOL`

</div>

- API keys must be configured through secure credentials.
- Google integrations require authorized OAuth access.
- Personal customer information should be handled responsibly.
- Credentials must not be stored in the public repository.
- Configure your own API access before executing the workflow.

**Never publish API keys, OAuth tokens, or private customer data.**

---

<div align="center">

### `12 // FUTURE UPGRADES`

`NEXT-GENERATION AUTOMATION MODULES`

</div>

| FEATURE | STATUS |
|---|:---:|
| Automated lead intake | IMPLEMENTED |
| Gemini-powered qualification | IMPLEMENTED |
| Lead scoring and classification | IMPLEMENTED |
| Google Sheets CRM integration | IMPLEMENTED |
| Email-based duplicate handling | IMPLEMENTED |
| Automated email responses | PLANNED |
| Telegram high-priority notifications | PLANNED |
| Google Calendar scheduling | PLANNED |
| AI proposal generation | PLANNED |
| Automated follow-up system | PLANNED |
| Lead analytics dashboard | PLANNED |

---

<div align="center">

### `13 // DEVELOPER PROFILE`

<img src="https://img.shields.io/badge/DEVELOPER-YUVARAJ_D-FF6B00?style=for-the-badge&logo=github&logoColor=black" />

# `YUVARAJ D`

**AI & DS STUDENT** · **AI ENTHUSIAST** · **STARTUP FOUNDER**

Building practical AI solutions, intelligent agents, and automation systems that connect technology with real-world business operations.

[![GitHub](https://img.shields.io/badge/GITHUB-YUVARAJ471-181717?style=for-the-badge&logo=github)](https://github.com/Yuvaraj471)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-CONNECT-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/yuvaraj-d-96a105398/)

```text
╔══════════════════════════════════════════════════╗
║                                                  ║
║   LEADFLOW.AI                                     ║
║                                                  ║
║   LESS MANUAL WORK.                              ║
║   MORE INTELLIGENT OPERATIONS.                   ║
║                                                  ║
║   [ SYSTEM STATUS: READY ]                       ║
║   [ END OF TRANSMISSION ]                        ║
║                                                  ║
╚══════════════════════════════════════════════════╝
```

### `BUILD. AUTOMATE. INNOVATE.`

**YUVARAJ.EXE // QUEST IN PROGRESS**

</div>
