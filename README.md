<div align="center">


# 🤖 AI Powered Sales Pipeline Automation



> **An intelligent, end to end lead management system that turns raw LinkedIn profile data into personalised proposals — fully automated using Make.com and the Claude AI API.**

<br/>

![Make.com](https://img.shields.io/badge/Make.com-6D00CC?style=for-the-badge&logo=make&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-CC785C?style=for-the-badge&logo=anthropic&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)
![Google Docs](https://img.shields.io/badge/Google_Docs-4285F4?style=for-the-badge&logo=googledocs&logoColor=white)
![Google Drive](https://img.shields.io/badge/Google_Drive-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)
![Calendly](https://img.shields.io/badge/Calendly-006BFF?style=for-the-badge&logo=calendly&logoColor=white)

<br/>

</div>

---

## 📋 Table of Contents

1. [The Problem](#-the-problem)
2. [The Solution](#-the-solution)
3. [Tech Stack](#-tech-stack)
4. [System Architecture](#-system-architecture)
5. [Pipeline Status Flow](#-pipeline-status-flow)
6. [Notion CRM Database](#-notion-crm-database)
7. [Automation Modules](#-automation-modules)
   - [Module 1 — LinkedIn Lead Gen Agent](#module-1--linkedin-lead-gen-agent)
   - [Module 2.1 — Email Outreach Agent](#module-21--email-outreach-agent)
   - [Module 2.2 — Stale Lead Flagging and Follow up Agent](#module-22--stale-lead-flagging-and-follow-up-agent)
   - [Module 3.1 — Sales Booking Agent](#module-31--sales-booking-agent)
   - [Module 3.2 — Calendly Booking Handler](#module-32--calendly-booking-handler)
   - [Module 4.1 — Proposal Creation Agent](#module-41--proposal-creation-agent)
   - [Module 4.2 — Call Manager: Reminder and Completion Agent](#module-42--call-manager-reminder-and-completion-agent)
8. [Proposal Templates](#-proposal-templates)
9. [Data Ingestion Decision](#-data-ingestion-decision)
10. [Design Decisions and Tradeoffs](#-design-decisions-and-tradeoffs)
11. [Live Resources](#-live-resources)
12. [Repository Structure](#-repository-structure)

---

## 🎯 The Problem

Solo consultants and independent specialists — brand strategists, content consultants, growth advisors — typically operate at full capacity with no operations support. Their entire pipeline runs on memory, scattered to do lists, and a cluttered inbox.

The result is a predictable set of failures:

| Pain Point | Real Impact |
|---|---|
| 📉 Inconsistent follow up | Warm leads go cold because no one chased them on time |
| ⏳ Manual proposal creation | Each proposal takes 2 to 3 hours of writing from scratch |
| 📅 Manual scheduling | Discovery calls are booked through back and forth emails |
| 🗂️ Stale CRM records | The database is always out of date, making pipeline visibility unreliable |
| 📬 No lead scoring | Every inbound connection gets the same attention regardless of fit |

**The consultant is the bottleneck in their own business.** They spend roughly 3 hours a day on non billable operational work — follow ups, proposals, scheduling, and CRM updates — instead of doing the client work they are actually paid for.

This system was built to solve exactly that.

---

## 💡 The Solution

A **five stage, fully connected AI automation pipeline** built on Make.com that handles the entire sales operation — from raw lead data through to a polished proposal in the client's inbox.

Every stage passes context to the next through a **Notion CRM that acts as the shared brain** of the system. Claude AI powers the intelligence layer: scoring leads, personalising outreach, analysing replies, and generating proposals — all without the consultant needing to write a single word from scratch.

**What the consultant does:** Reviews drafts, approves sends, and adds call notes.  
**What the system does:** Everything else.

![AI Powered Sales Pipeline Automation](<assets/Email Outreah agent.png>)

---

## 🛠️ Tech Stack

| Tool | Role |
|---|---|
| <img src="https://img.shields.io/badge/Make.com-6D00CC?style=flat&logo=make&logoColor=white" /> | Automation orchestration layer — all workflow logic lives here |
| <img src="https://img.shields.io/badge/Claude_API-CC785C?style=flat&logo=anthropic&logoColor=white" /> | AI engine — ICP scoring, outreach drafting, reply analysis, proposal generation |
| <img src="https://img.shields.io/badge/Notion-000000?style=flat&logo=notion&logoColor=white" /> | Central CRM and shared memory layer across all agents |
| <img src="https://img.shields.io/badge/Google_Sheets-34A853?style=flat&logo=googlesheets&logoColor=white" /> | Lead input layer — new rows trigger the pipeline |
| <img src="https://img.shields.io/badge/Gmail-D14836?style=flat&logo=gmail&logoColor=white" /> | All outreach, follow ups, booking emails, and proposals are saved as Gmail drafts |
| <img src="https://img.shields.io/badge/Google_Docs-4285F4?style=flat&logo=googledocs&logoColor=white" /> | Proposal generation using a locked master template |
| <img src="https://img.shields.io/badge/Google_Drive-4285F4?style=flat&logo=googledrive&logoColor=white" /> | Stores generated proposals and provides shareable links |
| <img src="https://img.shields.io/badge/Calendly-006BFF?style=flat&logo=calendly&logoColor=white" /> | Scheduling integration for discovery call booking and tracking |

---

## 🔄 System Architecture

The system runs across **7 automation scenarios** grouped into 4 functional stages. All agents are connected through the Notion CRM — no agent operates in isolation.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        AI SALES PIPELINE OVERVIEW                           │
├─────────────────┬─────────────────┬─────────────────┬───────────────────────┤
│  STAGE 1        │  STAGE 2        │  STAGE 3        │  STAGE 4              │
│  Lead Gen       │  Outreach       │  Booking        │  Proposal             │
├─────────────────┼─────────────────┼─────────────────┼───────────────────────┤
│ Google Sheets   │ 2.1 Email       │ 3.1 Reply       │ 4.1 Proposal          │
│ → Claude ICP    │ Outreach Agent  │ Analysis +      │ Creation Agent        │
│ → Notion CRM    │                 │ Calendly Draft  │                       │
│                 │ 2.2 Stale Lead  │                 │ 4.2 Call Manager      │
│                 │ + Follow up     │ 3.2 Calendly    │ (Reminder +           │
│                 │ Agent           │ Booking Handler │  Completion)          │
├─────────────────┴─────────────────┴─────────────────┴───────────────────────┤
│                   🗂️  NOTION CRM — SHARED CONTEXT LAYER                     │
│          Every agent reads from and writes to this central database          │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 🔁 Pipeline Status Flow

Each lead moves through clearly defined pipeline stages. The Notion CRM tracks every transition in real time.

```
New Lead
   │
   ▼
Outreach Sent  ◄─── User manually updates after sending Gmail draft
   │
   ├──► [7+ days no movement] ──► Follow up Sent
   │
   ▼
Reply Received  ◄─── User manually tags when reply arrives
   │
   ▼
Request Meeting  ◄─── User manually updates after sending booking email
   │
   ▼
Call Booked  ◄─── Auto updated via Calendly API check
   │
   ▼
Call Complete  ◄─── User marks complete + adds call notes in Notion
   │
   ▼
Draft Proposal  ◄─── Auto generated from call notes + Google Doc template
   │
   ▼
Proposal Sent  ◄─── User reviews, approves, and sends
   │
   ├──► Closed  ✅
   └──► Lost    ❌
```

> **Manual touchpoints are intentional design decisions.** No outreach is ever sent automatically without human review. The system creates the draft; the consultant maintains full control over what goes out.

---

## 📊 Notion CRM Database

The Notion CRM is not just a record store — it is the shared memory that allows every automation agent to read context and write results. A poorly designed database would break every downstream stage, so the schema was designed with all five pipeline stages in mind from the start.

**🔗 Live Notion CRM:** [View the Database](https://www.notion.so/342d5be27cb480b8a004e12abf9466ae?v=342d5be27cb480deb5b0000c18324775&source=copy_link)

![Notion CRM Database](<assets/db/db.png>)

### Database Fields

| Field | Type | Purpose |
|---|---|---|
| Name | Title | Lead's full name |
| Company | Text | Organisation name |
| Role / Title | Text | Job title for ICP evaluation |
| LinkedIn URL | URL | Profile reference link |
| Email | Email | Contact address for outreach |
| ICP Score | Number (1–10) | Claude's fit score against the ideal client profile |
| Classification | Select | Hot / Warm / Cold |
| Claude Summary | Text | Two sentence rationale from Claude explaining the classification |
| Pipeline Stage | Select | Current stage from 11 defined options |
| Reply Text | Text | Pasted reply for sentiment analysis |
| Reply Sentiment | Select | Positive / Neutral / Negative |
| Call Notes | Text | Discovery call notes — triggers proposal generation |
| Last Updated | Date | Timestamp — used to detect stale leads |
| Proposal Link | URL | Google Drive link to generated proposal |
| Owner | Person | Assigned consultant for filtering |

> 💡 **Fields like Proposal Link and Reply Text were not in the original specification but were added because downstream agents required them.** The CRM was designed as a working tool, not a checklist exercise.

---

## ⚙️ Automation Modules

---

### Module 1 — LinkedIn Lead Gen Agent

> **Identify → Score → Classify → Log**

**What it does:** Watches for new rows added to Google Sheets (the lead input layer), passes each profile to Claude for ICP scoring, and creates a structured Notion CRM record with the classification result.

**How it works:**
1. Google Sheets watches for new rows added by the user
2. A filter skips rows that have already been processed
3. Claude evaluates the profile against the Ideal Client Profile: a SaaS founder or D2C brand owner with 1 to 50 employees who is actively creating content
4. Claude returns a structured JSON response: ICP score out of 10, classification (Hot / Warm / Cold), and a two sentence rationale
5. JSON is parsed and a new Notion database record is created with pipeline stage set to **New Lead**
6. The Google Sheets row is updated to mark it as processed

![Module 1 — LinkedIn Lead Gen Agent](<assets/automation_images/1. LinkedIn Lead Gen Agent.png>)

**📝 LinkedIn Data Ingestion Decision**

The LinkedIn official API has significant restrictions — it requires partner approval, limits data access, and is not practical for solo consultant tooling. Third party scraping tools like Apify exist as alternatives, but introduce platform risk and additional cost.

For this build, **mock lead data was generated with the support of Gemini and Claude**, structured as realistic Google Sheets rows reflecting the types of profiles a consultant would encounter: founders, CMOs, growth leads, and operators across SaaS and D2C. The automation logic is identical to what would run with live data — the ingestion source is the only variable.

In a production environment, this stage would be connected to a third party enrichment tool (e.g., Apify's LinkedIn scraper) or a manual CSV export from LinkedIn's native export feature, both of which would populate the same Google Sheets schema and trigger the same workflow.

---

### Module 2.1 — Email Outreach Agent

> **Classify → Personalise → Draft → Queue**

**What it does:** When a new lead record appears in Notion, this agent reads the classification and generates a personalised outreach email tailored to the lead's profile. All emails land as **Gmail drafts** for the consultant to review before sending.

**How it works:**
1. Notion watches for new data source items (New Lead status)
2. A router splits the flow into two paths:
   - **Hot and Warm leads** → Claude generates a single personalised first touch email (max 150 words) referencing the lead's specific role, content context, or company. The prompt explicitly instructs Claude to avoid templated phrases and anchor the message in something specific to that person
   - **Cold leads** → Claude generates a three email nurture sequence spaced 7 days apart — Email 1 anchors on value, Email 2 uses social proof, Email 3 makes a direct ask — each saved as a separate Gmail draft
3. All output is parsed from JSON and saved as Gmail drafts
4. No email is ever sent automatically. The consultant reviews and sends manually, then updates the CRM to **Outreach Sent**

![Module 2.1 — Email Outreach Agent](<assets/automation_images/2.1 Email Outreach Agent.png>)

---

### Module 2.2 — Stale Lead Flagging and Follow up Agent

> **Monitor → Alert → Draft Follow up**

**What it does:** Runs on a schedule and scans the Notion CRM for leads that have not moved pipeline stage in 7 or more days. For stale leads, it sends the consultant an alert. For Hot and Warm leads with no reply, it also drafts a personalised follow up email.

**How it works:**
1. Notion searches for records where the Last Updated timestamp is 7 or more days in the past
2. A router splits into two paths:
   - **Stale leads (any classification)** → An alert email is sent directly to the consultant notifying them which leads need attention
   - **Hot and Warm leads with no reply** → Gmail is searched for any existing correspondence with that lead. Claude reads the original outreach and generates a contextually aware follow up that references the previous message. The follow up is saved as a Gmail draft. If the consultant sends it, the pipeline updates to **Follow up Sent**

![Module 2.2 — Stale Lead Flagging and Follow up Agent](<assets/automation_images/2.2 Stale Lead Flagging & Follow-up Agent.png>)

---

### Module 3.1 — Sales Booking Agent

> **Detect Interest → Draft Booking Email → Update CRM**

**What it does:** When the consultant marks a lead's reply as received, Claude reads the reply text and determines its sentiment. If the sentiment is Positive, a personalised booking email is drafted with a Calendly scheduling link. If Neutral or Negative, no action is taken.

**How it works:**
1. Gmail watches for incoming emails every 2 hours
2. Notion is searched to match the sender against known lead records
3. Claude reads the email body and classifies the sentiment: Positive, Neutral, or Negative
4. The Notion record is updated with the reply text and sentiment
5. If the sentiment is **Positive** only:
   - A second Claude call generates a warm, personalised booking email referencing what was discussed in the previous exchange
   - Calendly creates a single use scheduling link for the lead
   - The email is saved as a Gmail draft for the consultant's review
   - Once the consultant sends the email, they manually update the CRM to **Request Meeting**

![Module 3.1 — Sales Booking Agent](<assets/automation_images/3.1 Sales Booking Agent.png>)

---

### Module 3.2 — Calendly Booking Handler

> **Poll Calendly → Match Lead → Update CRM**

**What it does:** Polls the Calendly API to check for newly scheduled events and cross references them against Notion CRM records. When a match is found, the pipeline stage is automatically updated to **Call Booked**.

**How it works:**
1. An HTTP request hits the Calendly `/scheduled_events` endpoint
2. An iterator loops through all returned events
3. For each event, another HTTP request retrieves the invitee details
4. Notion is searched for a record matching the invitee's email
5. If a matching record exists, the pipeline stage is updated to **Call Booked**

![Module 3.2 — Calendly Booking Handler](<assets/automation_images/3.2 Calendly Booking Handler.png>)

---

### Module 4.1 — Proposal Creation Agent

> **Read Call Notes → Generate Proposal → Draft Email → Flag for Review**

**What it does:** When the consultant adds call notes to a Notion record and marks the call as complete, this agent reads those notes, generates a fully personalised proposal using a locked Google Doc master template, attaches the Drive link to a proposal delivery email, and saves both as drafts for the consultant's review.

**How it works:**
1. Notion watches for records where the call notes field has been populated and the status is **Call Complete**
2. Claude reads the call notes and extracts: the core problem discussed, the recommended service (retainer or audit), tailored deliverables, outcomes, investment amount, and next steps
3. JSON is parsed to structure the proposal content
4. A new Google Doc is created from the master template with all dynamic fields populated
5. Google Drive retrieves the shareable link for the generated document
6. A second Notion lookup retrieves the full lead record
7. Claude drafts a warm, professional proposal delivery email referencing the call by name and the lead's specific situation
8. The email is saved as a Gmail draft with the proposal Drive link included
9. The Notion CRM pipeline stage updates to **Draft Proposal**
10. The consultant reviews both the document and the email, then sends and updates the status to **Proposal Sent**

![Module 4.1 — Proposal Creation Agent](<assets/automation_images/4.1 Proposal Creation Agent.png>)

---

### Module 4.2 — Call Manager: Reminder and Completion Agent

> **Monitor Calls → Send Reminder → Confirm Completion → Update CRM**

**What it does:** Handles the full lifecycle of a booked discovery call. It sends a 24 hour reminder to the lead before the call, detects when the call has ended, and immediately prompts the consultant to add call notes so the proposal generation in Module 4.1 can trigger automatically.

> **⚠️ Calendly Pro Limitation**
>
> With a Calendly Pro account, this entire module could be handled natively inside Calendly itself:
> - The built in reminder feature automatically sends a 24 hour pre call email to the invitee
> - Webhooks fire in real time when a meeting ends, instantly notifying Make.com that the call is complete
> - A post call automated message can be sent directly to the consultant via Calendly, prompting them to add call notes
>
> Since this build uses the Calendly free tier (no webhook support), all three of these behaviours are replicated inside Make.com using scheduled polling against the Calendly API. The functional outcome is identical — the approach is just orchestrated through Make rather than Calendly natively.

**How it works (Make.com implementation):**
1. Notion is searched on a schedule for records with pipeline status **Call Booked**
2. A router checks two conditions against the scheduled call time:
   - **Call is within the next 24 hours** → A reminder email is sent directly to the lead confirming the upcoming session. The Notion record is updated to log that the reminder was sent
   - **Call time has passed** → A notification email is sent to the consultant prompting them to add call notes to the Notion record within 2 hours. The Notion record is updated to **Call Complete**, which activates the watch trigger in Module 4.1 and initiates proposal generation

![Module 4.2 — Call Manager: Reminder and Completion Agent](<assets/automation_images/4.2 Call Manager - Reminder & Completion Agent.png>)

---

## 📄 Proposal Templates

Proposals are generated from a professionally designed Google Doc master template. Claude populates all dynamic fields based on the call notes — the output is a client ready document, not a wall of raw AI text.

**🔗 Google Drive Folder:** [View Proposal Templates and Samples](https://drive.google.com/drive/folders/1IDsjTjkj7AWsbBH-y4zgZMoLBJYeJCOV?usp=sharing)

### Master Template (with dynamic placeholders)

The master template uses `{{variable}}` style placeholders that Make.com and Claude populate at generation time — covering what was discussed, the problem, the recommended solution, deliverables, investment, and next steps.

![Proposal Master Template](<assets/proposal_templates/master_template.png>)

### Sample Generated Proposal

A sample output showing how Claude populates the template with real call note context — client name, the specific problem surfaced on the call, tailored deliverables, and investment details.

![Sample Generated Proposal](<assets/proposal_templates/proposal.png>)

---

## 🧠 Data Ingestion Decision

| Option | Considered | Decision |
|---|---|---|
| LinkedIn Official API | ✅ Evaluated | ❌ Rejected — requires partner approval, limited data access, impractical for solo use |
| Third party scraping (Apify etc.) | ✅ Evaluated | ⚠️ Valid for production — introduces platform risk and cost |
| Manual CSV export from LinkedIn | ✅ Evaluated | ⚠️ Simple but fully manual, no automation trigger |
| **Mock data via Google Sheets** | ✅ Selected | ✅ **Chosen** — focus remains on automation logic, not data sourcing |

Mock lead profiles were generated with the support of Gemini and Claude to reflect realistic prospect types: SaaS founders, D2C CMOs, growth operators, and content leads. The data is structured identically to what a live enrichment tool would produce.

**In production:** Replace the Google Sheets input with a Zapier or Make webhook from Apify, PhantomBuster, or a LinkedIn CSV export. The automation from Step 2 onwards is unchanged.

---

## 🏗️ Design Decisions and Tradeoffs

### 1. No Auto Send on First Contact
Every outreach email is saved as a Gmail draft rather than sent automatically. This was a deliberate and non negotiable design decision — an AI generated message sent without review could damage the consultant's professional reputation. Human oversight at the send step costs 30 seconds and prevents irreversible mistakes.

### 2. Notion as the Central Brain
Rather than passing data between scenarios via Make.com's internal data structures, all agent state is read from and written to the Notion CRM. This means any agent can be re run independently, the consultant always has a human readable view of what happened, and debugging is straightforward.

### 3. LinkedIn DM vs Email
First touch outreach is delivered via Gmail. While LinkedIn DMs have higher visibility for warm connections, email provides more reliable delivery, allows for richer formatting, supports attachments, and does not depend on the lead's LinkedIn activity status. For a consultant whose primary sales asset is a polished written proposal, email is the correct channel.

### 4. Calendly Pro Limitation Workaround
Native Calendly webhooks require a Pro subscription. Rather than leaving this gap unbuilt, the booking detection and 24 hour reminder logic were implemented using Make.com's scheduled HTTP polling against the Calendly API. The functional outcome is identical — it runs on a schedule rather than event driven.

### 5. Proposal as a Google Doc, not Plain Text
The proposal is generated as a fully formatted Google Doc from a master template, not as inline email text or a paste of Claude output. This matches the consultant's existing workflow (Google Docs for proposals) and ensures the client receives a professional document rather than an AI text dump.

---

## 🔗 Live Resources

| Resource | Link |
|---|---|
| 🗂️ Notion CRM Database | [View Live CRM](https://www.notion.so/342d5be27cb480b8a004e12abf9466ae?v=342d5be27cb480deb5b0000c18324775&source=copy_link) |
| 📁 Proposal Templates and Samples | [View on Google Drive](https://drive.google.com/drive/folders/1IDsjTjkj7AWsbBH-y4zgZMoLBJYeJCOV?usp=sharing) |

---

## 📁 Repository Structure

```
📦 ai-sales-pipeline-automation
├── 📁 assets/
│   ├── 📁 automation_images/
│   │   ├── 🖼️  1. LinkedIn Lead Gen Agent.png
│   │   ├── 🖼️  2.1 Email Outreach Agent.png
│   │   ├── 🖼️  2.2 Stale Lead Flagging & Follow-up Agent.png
│   │   ├── 🖼️  3.1 Sales Booking Agent.png
│   │   ├── 🖼️  3.2 Calendly Booking Handler.png
│   │   ├── 🖼️  4.1 Proposal Creation Agent.png
│   │   └── 🖼️  4.2 Call Manager - Reminder & Completion Agent.png
│   ├── 📁 db/
│   │   └── 🖼️  db.png
│   └── 📁 proposal_templates/
│       ├── 🖼️  master_template.png
│       └── 🖼️  proposal.png
├── 📁 automation_files/
│   ├── 📄 1. LinkedIn Lead Gen Agent.blueprint.json
│   ├── 📄 2.1 Email Outreach Agent.blueprint.json
│   ├── 📄 2.2 Stale Lead Flagging & Follow-up Agent.blueprint.json
│   ├── 📄 3.1 Sales Booking Agent.blueprint.json
│   ├── 📄 3.2 Calendly Booking Handler.blueprint.json
│   ├── 📄 4.1 Proposal Creation Agent.blueprint.json
│   └── 📄 4.2 Call Manager - Reminder & Completion Agent.blueprint.json
└── 📄 README.md
```

> 💡 **Blueprint JSON files** are Make.com scenario exports. They can be imported directly into a Make.com workspace to recreate each automation scenario. You will need to reconnect your own credentials for Google Sheets, Notion, Gmail, Google Docs, Google Drive, Calendly, and the Claude API.

---

<div align="center">

**Built with Make.com · Claude API · Notion · Gmail · Google Workspace · Calendly**

*A five stage AI sales pipeline that gives solo consultants their time back.*

</div>
