# Automated Lead Collection and Management System

An n8n workflow that captures customer inquiries from a web form, validates them, blocks duplicates, categorizes each lead by budget, saves it to Google Sheets, emails the business owner and logs every result.

Built by CodeByKelly as Project 01 of an AI automation portfolio.

**Status:** working prototype, tested locally. See [Test results](#test-results) and [Limitations](#limitations) before using it with real customers.

## The problem

Small businesses receive inquiries from several places and handle them by hand. Leads get lost, owners forget to follow up, the same customer is entered twice, and staff waste time on data entry.

## What it does

1. A customer fills in an HTML form (name, email, phone, inquiry type, budget, message).
2. The form posts JSON to an n8n webhook.
3. n8n cleans and validates the data (email lowercased, phone converted to the 234 format, budget parsed as a number).
4. Invalid submissions get a `400` reply with a list of errors, and the rejection is logged.
5. Valid submissions are compared against every saved lead. A match on email OR phone is a duplicate. The existing record is never overwritten, no new row is created, and the customer still sees a friendly success message.
6. New leads get an ID, a category and the status `New`, and are appended to Google Sheets.
7. The business owner gets an HTML email with the lead details.
8. The customer gets a success reply, and the result is written to a `Logs` tab.

## Architecture

```mermaid
flowchart LR
  A[HTML form] --> B[Webhook]
  B --> C[Validate and Clean]
  C --> D{Is Valid?}
  D -- no --> E[Respond Invalid 400] --> F[Log Invalid]
  D -- yes --> G[Get Existing Leads]
  G --> H[Check Duplicate and Categorize]
  H --> I{Is Duplicate?}
  I -- yes --> J[Respond Duplicate] --> K[Log Duplicate]
  I -- no --> L[Save Lead to Sheet]
  L --> M[Notify Owner by Gmail]
  M --> N[Respond Success] --> O[Log Success]
```

The reply to the customer is sent before the log node runs, so a logging problem cannot delay or break the response. The email node is set to continue on error, so a failed email never hides a saved lead.

## Tech stack

| Part | Tool |
| --- | --- |
| Workflow engine | n8n 2.8.4 (self-hosted, local) |
| Frontend | HTML, CSS, JavaScript (single file, no dependencies) |
| Database | Google Sheets (prototype) |
| Notifications | Gmail through OAuth |
| Custom logic | JavaScript in n8n Code nodes |
| Runtime | Node.js 20.20.2 on Windows |

All tools used are free.

## Data model (Google Sheets)

`Leads` tab:

| Column | Purpose |
| --- | --- |
| lead_id | Unique ID, format `LD-` followed by a time-based code |
| full_name | Customer name |
| email | Lowercased, used for duplicate detection |
| phone | Digits only in the 234 format, used for duplicate detection |
| business_type | Inquiry type chosen on the form |
| budget | Number in naira |
| source | Where the lead came from (`web_form`) |
| lead_category | Hot, Warm or Cold |
| lead_status | Starts as `New` |
| created_at, updated_at | ISO timestamps |
| message | Inquiry description |

`Logs` tab: `timestamp`, `lead_id`, `email`, `result` (`created`, `duplicate` or `rejected`), `details`.

## Business rules

**Categorization (budget in naira):** Hot at 500000 and above, Warm from 100000 to 499999, Cold below 100000.

**Duplicate policy:** a lead is a duplicate if the normalized email OR the normalized phone matches a saved row. Email and phone are both mandatory, so a missing email is rejected as invalid. Existing data is never overwritten.

## Setup

Tested with Node.js 20.20.2 and n8n 2.8.4 on Windows.

1. Install Node.js 20 or newer.
2. Start n8n: `npx n8n`, then open `http://localhost:5678` and create the owner account. Running n8n from `npx` downloads a large package, so use a connection with enough data.
3. Create a Google Cloud project and enable the Google Sheets API, Google Drive API and Gmail API.
4. Configure the OAuth consent screen (External, Testing) and add your Google account as a test user.
5. Create an OAuth client of type Web application with this redirect URI: `http://localhost:5678/rest/oauth2-credential/callback`
6. Create a Google Sheet named `Lead Collection Database` with the `Leads` and `Logs` tabs and the columns above. Set the phone column to Plain text.
7. In n8n, import `workflow/lead-collection-system.json`, create Google Sheets and Gmail credentials with your Client ID and Secret, and select your spreadsheet in each Sheets node.
8. In the `Notify Owner` node, set the recipient address.
9. In the Webhook node, add the option Allowed Origins (CORS) and set it to `*` for local development.
10. Click Publish.
11. Open `index.html` and check that `WEBHOOK_URL` is `http://localhost:5678/webhook/lead-submit`.
12. Open `index.html` in a browser and submit a test lead.

n8n must be running for the form to work.

## Security notes

- Google credentials live only inside n8n. The form contains no keys or secrets.
- The form collects only the fields needed to follow up.
- Allowed Origins is `*` for local development. Restrict it to your real domain before any public use.
- The webhook has no authentication or rate limiting yet.

## Test results

Each result below comes from a run on the real workflow, checked in the form, Google Sheets, the Logs tab or Gmail.

| # | Test | Result |
| --- | --- | --- |
| 1 | Valid submission | Passed. Success reply, row saved, `created` log, email received |
| 2 | Missing name | Passed. `400` with "Full name is required" |
| 3 | Invalid email | Passed. `400` with "A valid email address is required" |
| 4 | Missing phone | Passed. `400` with "A valid Nigerian phone number is required" |
| 5 | Duplicate email | Passed. Same email in capitals matched. No new row, no email, `duplicate` logged. Found and fixed a bug first (invalid JSON in the duplicate reply) |
| 6 | Duplicate phone | Passed. Phone written as `+234 803 555 0142` matched the saved `2348035550142` |
| 7 | Invalid budget | Passed. `400` with "Budget must be a valid number" |
| 8 | Google Sheets insertion | Passed |
| 9 | Email notification failure | Passed. With an invalid recipient, the form still showed success, the lead was saved and the log said "Lead saved. Email failed" |
| 10 | Webhook failure | Partial. Offline: the form showed a clear error and kept the typed data. Wrong webhook path: the browser blocked the reply (CORS) and the server returned `500`. Recovery after going back online produced duplicate records (see Limitations) |
| 11 | Repeated submission | Passed when submissions are sent 1 after the other. Failed when 2 overlapping submissions arrived within seconds (see Limitations) |
| 12 | Retry and recovery | Recovery: after restoring the valid email address, a new submission was processed successfully. Retry on fail is set to 3 tries on the email node but was not verified |

## Limitations

- **Concurrent submissions.** The duplicate check reads saved rows, so 2 submissions that overlap can both be treated as new. In 1 test this produced 2 emails and 2 `created` log entries, but only 1 row in `Leads`. The exact cause was not proven. Google Sheets is not suitable as a database for simultaneous users.
- **Lost log rows under bursts.** When 6 requests were sent within seconds, 4 log rows were missing. The same checks sent 6 seconds apart were all logged.
- **Slow runs.** Run times ranged from about 2 seconds to 77 seconds on the test connection. The form waits 20 seconds, so a slow run can show a timeout message even though the lead was saved.
- **Lead status is not updated automatically.** Leads start as `New`. Moving them to Contacted or Converted is a manual edit in the Sheet.
- **Runs locally.** The webhook is `localhost`, so only a machine running n8n can receive leads.
- **Retry on email failure** is configured but was not verified.
- The n8n npm package prints a deprecation notice recommending the official Docker image for hosting.

## Future improvements

1. Replace Google Sheets with PostgreSQL or Supabase and enforce unique email and phone constraints.
2. Process submissions 1 at a time, or use a database upsert, to remove the duplicate race.
3. Add an automated status workflow for Contacted and Converted.
4. Add AI lead classification and scoring behind the current rules.
5. Connect a CRM and WhatsApp or SMS notifications.
6. Host n8n with Docker, add webhook authentication, spam protection and rate limiting.
7. Add an error workflow that alerts the owner when a run fails.

## Repository layout

```
index.html                              Customer submission form
workflow/lead-collection-system.json    Exported n8n workflow (credentials not included)
docs/screenshots/                       Workflow, form, Sheet and email screenshots
```
