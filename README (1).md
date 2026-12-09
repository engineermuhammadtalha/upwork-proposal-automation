# AI Upwork Proposal Generator (n8n Automation)

An end-to-end n8n workflow that collects Upwork job listings, stores them in Google Sheets, uses Google Gemini to write a draft proposal for each job, and emails me when the drafts are ready for review.

**Nothing is sent to clients automatically.** Every proposal is saved as a draft so a human reviews it before it is used.

---

## Table of Contents

1. [Overview](#overview)
2. [Problem It Solves](#problem-it-solves)
3. [Tech Stack](#tech-stack)
4. [Workflow Architecture](#workflow-architecture)
5. [Node-by-Node Explanation](#node-by-node-explanation)
6. [Google Sheet Structure](#google-sheet-structure)
7. [Setup Guide](#setup-guide)
8. [How to Run](#how-to-run)
9. [Cost and Performance Notes](#cost-and-performance-notes)
10. [What I Changed From the Original Template](#what-i-changed-from-the-original-template)
11. [Problems I Hit and How I Fixed Them](#problems-i-hit-and-how-i-fixed-them)
12. [Customization Ideas](#customization-ideas)
13. [Security Notes](#security-notes)
14. [Limitations](#limitations)
15. [Future Improvements](#future-improvements)
16. [Credits](#credits)
17. [Author](#author)

---

## Overview

Writing a good proposal for every freelance job takes time. This workflow automates the first draft:

1. It fetches fresh Upwork job listings.
2. It saves them to a Google Sheet so there is a clear record.
3. It asks Google Gemini to write a tailored proposal draft for each job.
4. It saves the drafts back to the sheet.
5. It sends me email notifications at two points: when new jobs are found, and when drafts are ready.

The goal is to save time on writing while keeping a human in control of what is actually sent.

---

## Problem It Solves

- Searching Upwork and copying job details by hand is slow and repetitive.
- Writing a custom proposal from scratch for each job is time-consuming.
- Without a tracking sheet, it is easy to lose track of which jobs were seen or answered.

This workflow handles the collecting, tracking and first-draft writing, so my time goes into reviewing and improving proposals instead of starting from a blank page.

---

## Tech Stack

| Tool | Purpose |
|---|---|
| **n8n Cloud** | Workflow automation platform that runs everything |
| **Apify** | Scrapes Upwork job listings through an Apify Actor |
| **Google Gemini 2.5 Flash** | Writes the proposal drafts (via the Google Gemini Chat Model node) |
| **Google Sheets** | Stores jobs, proposals and status |
| **Gmail** | Sends notification emails |

---

## Workflow Architecture

The workflow has two connected stages.

**Stage 1: Collect jobs**

```
Manual Trigger
      |
      v
Run Upwork Actor (Apify)
      |
      v
Get the Dataset from Upwork Actor
      |
      v
Add the Extracted Data in Sheets (Append Row)
      |
      v
Count the New Jobs
      |
      v
Send Email Notification (Gmail)
```

**Stage 2: Write proposals**

```
Get row(s) in sheet
      |
      v
If (filter rows that still need a proposal)
      |
      v
Proposal Crafting (AI chain)
   |-- Google Gemini Chat Model
   |-- Structured Output Parser
      |
      v
Edit Fields
      |
      v
Append or update row in sheet
      |
      v
Summarize
      |
      v
Send a message (Gmail)
```

---

## Node-by-Node Explanation

### Stage 1: Collect jobs

**When clicking 'Execute workflow'**
Manual trigger. The workflow only runs when I start it, which keeps API and AI costs under control.

**Run Upwork Actor for Listed Jobs**
An Apify node that starts the Upwork scraper Actor.

**Get the Dataset from Upwork Actor**
Retrieves the scraper's results. It is set to **Run an Actor and Get Dataset**, so the output contains real job data (title, URL, job type, hourly budget range, applicants, publish time and more) instead of run metadata.

**Add the Extracted Data in Sheets**
A Google Sheets node set to **Append Row**. Each job becomes a new row in the sheet.

**Count the New Jobs**
A Summarize node that counts how many jobs were added, used in the first notification email.

**Send Email Notification**
A Gmail node that emails me that new jobs were found.

### Stage 2: Write proposals

**Get row(s) in sheet**
Reads the rows from the Google Sheet.

**If**
Splits rows so that only the ones that need a proposal continue to the AI step.

**Proposal Crafting**
An AI chain node. It receives each job and produces a structured proposal draft.
- **Google Gemini Chat Model**: the language model, set to Gemini 2.5 Flash.
- **Structured Output Parser**: forces the AI to return its answer in a fixed format so it can be saved into sheet columns reliably.

**Edit Fields**
Prepares the AI output so it matches the sheet columns.

**Append or update row in sheet**
Saves the proposal back to the matching row in the Google Sheet.

**Summarize**
Counts the processed items. The aggregation is set to **Count** on the `name` field.

**Send a message**
A Gmail node that emails me that the drafts are ready to review.

---

## Google Sheet Structure

Create a Google Sheet (for example named `upwork jobs`) with a tab called `Sheet1`. Row 1 must contain column headers. The workflow appends job data and then writes proposals into the sheet, so the headers must exist before the first run.

A suggested starting set of headers:

```
id | title | url | description | budget | skills | proposal | status
```

Notes:
- The Sheets nodes use column names to place data. If a name in the sheet does not match a field the workflow writes, that value is skipped or the node may fail.
- After your first run, compare the columns n8n created against the fields you expect, and adjust the headers if needed.
- Keep row 1 intact when clearing old data. Delete only rows 2 and below.

---

## Setup Guide

### Prerequisites

- An **n8n Cloud** account (a free trial works for testing)
- An **Apify** account (free monthly credit is included)
- A **Google account** for Sheets and Gmail
- Access to **Google Gemini** through either n8n's built-in credits or your own API key from Google AI Studio

### Step 1: Import the workflow

1. Download `upwork-proposal-workflow.json` from this repository.
2. In n8n, create a new workflow.
3. Click the three dots (⋯) at the top right and choose **Import from File**.
4. Select the JSON file and save the workflow.

Imported workflows do not include credentials, so you must connect your own accounts.

### Step 2: Connect Google Gemini

1. Open the **Google Gemini Chat Model** node.
2. Either use the available n8n credits, or create a new credential and paste your own API key from `aistudio.google.com/apikey`.
3. Keep the model set to **Gemini 2.5 Flash**. Pro models are slower and cost more.

### Step 3: Connect Google Sheets

1. Create a Google Sheet with headers in row 1 (see above).
2. Open **Add the Extracted Data in Sheets** and create a credential with **Sign in with Google**.
3. Pick your spreadsheet and `Sheet1`.
4. Reuse the same credential in **Get row(s) in sheet** and **Append or update row in sheet**, and select the same spreadsheet and sheet in each.

### Step 4: Connect Gmail

1. Open **Send Email Notification** and create a credential with **Sign in with Google**.
2. Set **To** to your own email address.
3. Make sure **Subject** and **Message** contain text. Suggested text:
   - Subject: `New Upwork jobs found`
   - Message: `The workflow found new Upwork jobs and added them to your Google Sheet.`
4. Open **Send a message**, select the same Gmail credential, and fill in:
   - To: your own email address
   - Subject: `Upwork proposal drafts are ready`
   - Message: `New proposal drafts were generated and saved in your Google Sheet. Please review them before sending.`

### Step 5: Connect Apify

1. Open **Run Upwork Actor for Listed Jobs**.
2. Click **Connect to Apify** and allow access (or use **setup manually** with an API token from Apify Console, under Settings, then API & Integrations).
3. Select the Upwork scraper Actor. Check its pricing first, since some Actors charge rental or per-result fees.
4. Open **Get the Dataset from Upwork Actor**, select the same credential and the same Actor, and set the operation to **Run an Actor and Get Dataset**.

### Step 6: Add a limit (recommended)

1. Add a **Limit** node between **Get the Dataset from Upwork Actor** and **Add the Extracted Data in Sheets**.
2. Set **Max Items** to a small number such as `3` or `5`.

### Step 7: Personalize the proposal prompt (recommended)

1. Open **Proposal Crafting**.
2. Replace the sample profile text with your own skills, experience and projects.
3. Keep the instructions that tell the AI to write a draft for human review.

---

## How to Run

1. Clear old data: delete rows 2 and below in the Google Sheet (keep the headers).
2. In n8n, click **Execute workflow**.
3. Watch the nodes turn green as each step finishes.
4. Check the Google Sheet for the new jobs and proposal drafts.
5. Check your Gmail inbox for the two notification emails.
6. Review and edit each proposal before using it anywhere.

---

## Cost and Performance Notes

- **Gemini runs once per row that reaches the AI step.** In one test run the AI processed 35 rows because older rows were still in the sheet, which made the run slow and used up credits. Clearing old rows and limiting new jobs to a small number makes runs fast.
- Apify returned around 100 jobs when no limit was applied. A Limit node avoids processing more jobs than needed.
- Gemini 2.5 Flash is a good balance of speed and cost. Switching to a larger model will usually be slower.
- Watch Apify usage. The free monthly credit is limited, and some Actors charge extra.

---

## What I Changed From the Original Template

This project started from a public n8n template (see [Credits](#credits)). The template did not work out of the box in my account, so I had to configure and repair parts of it:

- Connected my own Apify, Google Sheets, Gmail and Google Gemini accounts.
- Removed the template's sticky-note instructions from the canvas after following them.
- Set the dataset node to **Run an Actor and Get Dataset** so it returns real job data.
- Changed the first Google Sheets node from **Get Row(s)** to **Append Row** so it saves jobs.
- Created the Google Sheet and its header row.
- Fixed the **Summarize** node by giving it a field to count.
- Added a limit on the number of jobs to keep runs fast and cheap.
- Rewrote the notification email subjects and messages.

> If you also rewrote the Proposal Crafting prompt with your own profile, add it to this list.

---

## Problems I Hit and How I Fixed Them

| Problem | Cause | Fix |
|---|---|---|
| Red warning triangles on many nodes after import | Imported workflows do not carry credentials | Connected my own accounts and reused each credential across nodes of the same service |
| Gmail nodes still showed warnings | Subject and Message fields were blank, and one To field had a placeholder address | Filled in all three fields |
| Apify Actor field showed a warning | The Actor ID from the template could not be used as-is | Selected a working Actor by ID and checked its pricing |
| Workflow stopped after the first Sheets node | The node was set to **Get Row(s)** on an empty sheet, so it returned nothing and n8n stopped | Changed the operation to **Append Row** |
| Output showed run details (status, stats) instead of jobs | The dataset node was only running the Actor again | Used **Run an Actor and Get Dataset** |
| Summarize node error: "You need to add at least one aggregation ... with non empty 'Field'" | The Field box was empty | Entered `name` as the field to count |
| Gemini step took very long | 35 rows in the sheet all went through the AI | Cleared old rows and limited new jobs |

---

## Customization Ideas

- **Keyword filtering:** add search keywords to the Actor's Input JSON (for example `n8n`, `Python automation`, `AI agents`). The exact field names depend on the Actor you use.
- **Your own profile:** edit the Proposal Crafting prompt so proposals reflect your real skills and past projects.
- **Different tone or length:** change the prompt instructions for a shorter, more formal or more casual proposal.
- **Different model:** swap the Gemini model, or replace it with another language model node.

---

## Security Notes

- Exported n8n workflow files normally do not contain API keys, but **always open the JSON file and check it** before publishing.
- Replace any personal email address in the JSON with a placeholder such as `your-email@example.com`.
- Never commit API keys, tokens or credential screenshots to this repository.
- Do not show credential windows in screen recordings.
- Proposals are drafts only. Review each one before sending it to a client.

---

## Limitations

- The workflow is started manually and does not run on a schedule yet.
- It depends on a third-party Apify Actor, whose availability, pricing and output format can change.
- The Actor may return jobs that do not match your skills unless you add keyword filters.
- AI-written proposals can contain mistakes or generic wording, so human review is required.
- Scraping a website may be restricted by that website's terms of service. Check the terms and use the workflow responsibly.

---

## Future Improvements

- Run on a daily schedule.
- Filter jobs by keywords, budget range and client history.
- Score each job for fit and only generate proposals for the best matches.
- Skip jobs that already exist in the sheet to avoid duplicates.
- Add a status column so I can track which proposals were sent and which jobs were won.
- Send notifications to Telegram or Slack in addition to Gmail.

---

## Screenshots

Add your own images here after uploading them to the repository:

```
![Workflow canvas](screenshots/workflow-canvas.png)
![Google Sheet output](screenshots/google-sheet.png)
![Email notification](screenshots/gmail-notification.png)
```

---

## Credits

This project is based on the public template **"Automate AI Upwork proposal generation with Apify, Google Gemini & Sheets"** by Intuz. I imported it, then configured, debugged and adapted it as described above. All credit for the original design goes to its author.

---

## Author

**Muhammad Talha**
Software Engineering student focused on Python, AI automation, n8n, API integration and web scraping.

- GitHub: `https://github.com/YOUR-USERNAME`
- Email: `your-email@example.com`
