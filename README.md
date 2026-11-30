# AI Leads Manager

**Capture, qualify and follow up on every website lead automatically, built with n8n and Google Gemini.**

![AI Leads Manager](docs/cover.png)

> **Project type:** Portfolio prototype built to a real client requirement. Self-hosted n8n (Docker). Not yet deployed for a client.

---

## The problem

Small businesses and agencies get enquiries through a website form, then lose time copying them into a spreadsheet or CRM by hand. Good leads wait hours for a reply, and nobody follows up with the ones who go quiet.

## What it does

**1. Lead capture and AI qualification (runs on every form submission)**

1. A lead fills in a **"Get a Free Quote"** form: name, email, company, phone, budget (dropdown) and project details.
2. **Google Gemini** (via n8n's Information Extractor) reads the submission and returns structured fields:
   - **Lead quality:** Hot / Warm / Cold
   - **Score:** 1–10, kept consistent with the rating (Hot = 8–10, Warm = 4–7, Cold = 1–3)
   - **Service needed:** a short phrase
   - **Summary:** one sentence describing the lead
   - **Reason:** why it got that rating
3. The AI step **retries automatically** if the model call fails.
4. The lead and its AI classification are saved as a new row in a **Google Sheets CRM**, with `Status = New` and `Follow-up Sent = No`.
5. An **instant Gmail alert** is sent for every new lead. Hot leads are flagged in the subject line (`🔥 HOT LEAD: …`) so they stand out in your inbox.

**2. Automatic follow-up (runs daily at 10:00)**

1. Finds leads that are still `Status = New` and haven't had a follow-up yet.
2. Sends each one a short, personalised follow-up email asking to book a 15-minute call.
3. Marks the row `Follow-up Sent = yes`, so no lead is emailed twice.

### Rating rules

| Rating | Criteria |
|---|---|
| 🔥 Hot | Clear, specific project **and** budget of $5,000 or more |
| 🟡 Warm | Clear, specific project, budget under $5,000 |
| 🔵 Cold | Too vague to identify a project, spam, or unrelated |

## Architecture

```
Quote form ──▶ Gemini (Information Extractor, auto-retry) ──▶ Google Sheets CRM ──▶ Gmail alert
                                                                   ▲
Daily schedule (10:00) ──▶ Find un-followed "New" leads ──▶ Send follow-up ──▶ Mark "Follow-up Sent"
```

![Workflow](screenshots/workflow-canvas.png)

## Tech stack

- **n8n:** workflow orchestration (self-hosted in Docker)
- **Google Gemini API:** lead classification via n8n's Information Extractor
- **Google Sheets API:** lightweight CRM
- **Gmail API:** alerts and follow-up emails
- **Google Cloud OAuth2:** custom OAuth app for self-hosted n8n

## Screenshots

| Quote form | Classified leads in the CRM |
|---|---|
| ![Form](screenshots/form.png) | ![CRM](screenshots/sheet-classified-leads.png) |

| Hot-lead alert | Follow-up email |
|---|---|
| ![Alert](screenshots/hot-lead-alert.png) | ![Follow-up](screenshots/follow-up-email.png) |

🎥 **Demo video:** [watch the full walkthrough]([LINK_TO_DEMO_VIDEO](https://youtu.be/Ma37QATbU-Y))

## Testing

Tested with **10** test leads covering 

## Setup

1. **Import** `workflow/ai-leads-manager.json` into n8n (Workflows → Import from file).
2. **Create a Google Sheet** with a tab named `Leads` and these exact column headers in row 1:
   `Date | Name | Email | Company | Phone | Budget | Message | Lead Quality | Score | Service Needed | Summary | Reason | Status | Follow-up Sent`
   Format the **Phone** column as plain text so leading `+` signs and country codes are kept.
3. **Add credentials** in n8n:
   - Google Gemini API key
   - Google Sheets OAuth2
   - Gmail OAuth2
   For self-hosted n8n, create your own OAuth app in Google Cloud with the Sheets, Drive and Gmail APIs enabled. If the app's consent screen is in *Testing* mode, Google refresh tokens expire after 7 days.
4. **Replace placeholders** in the nodes:
   - `YOUR_SHEET_ID`: in the three Google Sheets nodes and the link in the alert email
   - `you@example.com`: the address that receives lead alerts
   - `YOUR_NAME`: the signature in the follow-up email
5. **Activate** the workflow and open the form URL from the form trigger node.

## Data privacy

Lead data is personal data. The Gemini API's free tier allows Google to use submitted content to improve its products, so **use a paid API tier (or the client's own key) for real leads**, and keep demo data fictional.

Built by **Muhammad Usman**: Android Developer (Kotlin, Compose) | AI Integration & n8n Automation
