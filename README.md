# GariSeba

GariSeba is a bilingual (Bangla/English) web app that helps drivers in Dhaka request roadside help and get basic guidance about car problems. Customers submit a request with their location, vehicle details and photos, then follow its progress through a private tracking page. Staff (owners, dispatchers, viewers and technicians) manage the queue, assign technicians, issue PDF bills, record payments and publish appointment slots. The project is built with React, Tailwind CSS, Node.js, Express and MongoDB, with optional AI, email and SMS integrations.

---

## Table of Contents

1. [Flow Diagram](#flow-diagram)
2. [How to Run](#how-to-run)
3. [Project Files](#project-files)
4. [Technologies Used](#technologies-used)
5. [Main Flows and Staff Roles](#main-flows-and-staff-roles)
6. [Optional Integrations](#optional-integrations)
7. [Version History and Feature Guide](#version-history-and-feature-guide)
8. [API Overview](#api-overview)
9. [Data and Maintenance](#data-and-maintenance)
10. [Testing and Troubleshooting](#testing-and-troubleshooting)
11. [References](#references)

---

## Flow Diagram

### Class diagram: roles and system components

```mermaid
classDiagram
    direction LR

    class Customer {
        +checkServiceArea()
        +askAssistant()
        +submitRequest()
        +trackRequest()
        +rateService()
        +downloadBill()
        +bookAppointment()
    }
    class CustomerAccount {
        +register()
        +viewServiceHistory()
        +linkEarlierRequest()
        +recoverPassword()
    }
    class Owner {
        +manageTechnicians()
        +viewReports()
        +configurePricingAndAreas()
        +deleteRequests()
        +testAIConnection()
    }
    class Dispatcher {
        +updateStatus()
        +assignTechnician()
        +setArrivalEstimate()
        +issuePDFBill()
        +recordPayments()
        +publishAppointments()
    }
    class Technician {
        +viewAssignedRequests()
        +startWork()
        +completeWork()
        +updateNotesAndEstimate()
    }
    class Viewer {
        +readQueue()
        +readDetails()
    }
    class ReactClient {
        +CustomerSite
        +StaffPortal
    }
    class ExpressAPI {
        +CSRFProtection
        +RoleChecks
        +RequestService
        +BillingService
        +AppointmentService
        +NotificationWorkers
    }
    class MongoDB {
        +requests
        +photos
        +staffAccounts
        +customerAccounts
        +appointments
        +auditLog
    }
    class AIProvider {
        +OpenAI
        +Anthropic
    }
    class ResendEmail
    class TwilioSMS
    class ClamAV

    Customer <|-- CustomerAccount : optional sign-in
    Dispatcher <|-- Owner : adds owner rights
    Viewer <|-- Dispatcher : adds edit rights
    Customer --> ReactClient : uses
    Owner --> ReactClient : staff login
    Dispatcher --> ReactClient : staff login
    Technician --> ReactClient : staff login
    Viewer --> ReactClient : staff login
    ReactClient --> ExpressAPI : same-origin HTTPS + CSRF token
    ExpressAPI --> MongoDB : stores all data
    ExpressAPI --> AIProvider : optional, with consent
    ExpressAPI --> ResendEmail : optional status emails
    ExpressAPI --> TwilioSMS : optional status SMS
    ExpressAPI --> ClamAV : optional photo scan
```

### Request lifecycle

```mermaid
flowchart LR
    A[Customer opens /request] --> B[Area check and vehicle details]
    B --> C[Photos, review and consent]
    C --> D[Request received]
    D --> E[Staff confirms]
    E --> F[Technician assigned with arrival estimate]
    F --> G[In progress]
    G --> H[Completed]
    H --> I[Staff issues PDF bill]
    I --> J[Staff records payment or refund]
    H --> K[Customer rates service]
    D -.-> L[Customer tracks with reference and private key]
    E -.-> M[Optional email or SMS updates]
```

---

## How to Run

### Requirements

- **Node.js 22.12 or newer** (Node 24 recommended): [nodejs.org](https://nodejs.org/en/download)
- **MongoDB**: a local install ([MongoDB Community](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-windows/)), Docker, or MongoDB Atlas
- Internet access for the first install

### Run locally (Windows PowerShell)

Open PowerShell in the extracted `gariseba-mern` folder (the one containing `package.json`) and run:

```powershell
node -v
npm.cmd ci
npm.cmd run setup
Test-NetConnection 127.0.0.1 -Port 27017
npm.cmd run create-admin -- owner owner
npm.cmd run seed
npm.cmd run build
npm.cmd start
```

| Command | What it does |
| --- | --- |
| `npm.cmd ci` | Installs the exact locked dependencies |
| `npm.cmd run setup` | Creates `.env` with random secrets; keeps any existing `.env`. Default database is `mongodb://127.0.0.1:27017` |
| `Test-NetConnection ...` | Checks MongoDB is reachable. Continue when it reports `TcpTestSucceeded : True` |
| `npm.cmd run create-admin -- owner owner` | Creates the first owner account (username `owner`, role `owner`) and asks for a password |
| `npm.cmd run seed` | Optional. Adds clearly labeled sample pricing rates |
| `npm.cmd run build` | Builds the frontend |
| `npm.cmd start` | Starts the server (keep the terminal open) |

Notes:

- Password rules: at least 12 characters, at most 72 UTF-8 bytes, with a letter and a number. Typing is hidden. Re-running for the same username resets its credentials and revokes its sessions.
- If MongoDB is a Windows service, check it with `Get-Service *Mongo*`. If stopped, run `Start-Service MongoDB` in an administrator PowerShell.
- **On macOS or Linux, replace `npm.cmd` with `npm`.**
- For frontend development with hot reload, run `npm run dev` instead of `build` and `start`, then open the Vite URL (<http://127.0.0.1:5173>). Vite proxies API calls to Express.

Open:

- Customer site: <http://localhost:3000>
- Staff portal: <http://localhost:3000/admin>
- Health check: `Invoke-RestMethod http://localhost:3000/api/health` should show `ok True`

### MongoDB alternatives

| Setup | What to do |
| --- | --- |
| Local Docker Desktop | With the local Windows service stopped or absent, run `docker compose up -d mongo`. The sample Compose file binds MongoDB to loopback and uses a persistent volume. |
| MongoDB Atlas | In `.env`, set `MONGODB_URI` to your Atlas connection string and `MONGODB_DB` to your app database. Allow your IP in Atlas network access and give the database user access to this database. Skip the local port check. |

---

## Project Files

```text
gariseba-mern/
├── package.json            # Scripts: setup, create-admin, seed, build, start, dev, test, backup, import:sqlite
├── .env                    # Local configuration and secrets (created by `npm run setup`; never commit)
├── compose.yaml            # Local MongoDB via Docker (loopback only, persistent volume)
├── web/                    # Vite frontend: customer site and staff portal (React, Tailwind CSS)
├── src/                    # Express routes, storage layer and shared business logic
├── scripts/                # Setup, staff creation, sample pricing, SQLite import, backup
└── docs/
    ├── V2.8_GUIDE.md       # Payments, appointments and customer history: behavior, permissions, tests
    ├── SMS_SETUP.md        # Twilio SMS setup and live test steps
    └── (Word guide)        # Original GariSeba setup guide, in Bangla
```

---

## Technologies Used

- **React + HTML + CSS:** Builds the bilingual customer site and the role-based staff portal as one frontend application.
- **Tailwind CSS:** Provides responsive layouts, dark/light theme support, and consistent styling across customer and staff screens.
- **Vite:** Powers the development server with hot reload and builds the production frontend bundle.
- **Node.js + Express:** Serves the same-origin API and frontend, with session cookies and CSRF protection on state changes.
- **MongoDB:** Stores requests, status history, photos, accounts, appointments and audit entries; atomic updates keep data consistent.
- **Docker Compose:** Runs a local MongoDB bound to loopback with a persistent volume for development.
- **bcrypt:** Hashes staff and customer passwords; tracking keys and recovery codes are also stored only as hashes.
- **OpenAI / Anthropic (optional):** Generates labeled AI guidance in the assistant after explicit customer consent.
- **Resend (optional):** Sends consented status emails through a retry queue and lets staff check delivery status.
- **Twilio (optional):** Sends opt-in SMS status updates to the callback number with bounded retries.
- **ClamAV (optional):** Scans uploaded photos for malware; images are always validated and re-encoded regardless.
- **Automated tests:** Unit and integration tests run against temporary, randomly named MongoDB databases.

---

## Main Flows and Staff Roles

### Routes

| Route | What it does |
| --- | --- |
| `/` | Service choices, instructions, emergency contact, FAQ, language and theme controls |
| `/request` | Five-step request: area check, optional map pin, tentative guidance, pricing, private photo drafts, review and consent |
| `/assistant` | Car questions and follow-ups with optional provider AI. **Use in request** copies a message into the problem field. |
| `/track` | Private lookup with reference and tracking key: status history, bill, feedback, correction and deletion. Active requests refresh once a minute. |
| `/appointments` | Customers book a published time slot using their reference and tracking key |
| `/account` | **My services**: customer account, service history, link earlier requests |
| `/privacy` | How request, photo, AI and WhatsApp data are handled |
| `/admin` | Staff queue with filters, request details, owner settings, reports and audit log |

A submission starts as **Received**; staff then confirm it. WhatsApp opens a prepared message only after the customer opts in and presses Send. Verify the inherited `WHATSAPP_NUMBER` before public use.

### Staff roles

| Role | Access |
| --- | --- |
| `viewer` | Read the queue, request details, history and photos |
| `technician` | Own assigned requests and photos; work progress, notes and arrival estimate on open requests |
| `dispatcher` | Viewer access plus status, technician assignment, arrival estimates, internal notes, bills, payments, appointments, correction review, email delivery checks and failed-email retries |
| `owner` | Dispatcher access plus delete, technician roster/login accounts, reports/CSV, price rules, service areas, settings and activity log |

Create extra owner, dispatcher or viewer accounts with `npm run create-admin -- <username> <role>`. Technician logins are created by an owner under **Technicians → Login account**.

---

## Optional Integrations

### Live AI assistant

Built-in symptom guidance works on a fresh setup. For provider-generated answers, add these to `.env` and restart:

```dotenv
AI_PROVIDER=openai
AI_API_KEY=your-provider-api-key
AI_MODEL=your-enabled-model-id
```

Use `AI_PROVIDER=anthropic` for Claude. The customer must opt in on the assistant page. The request form always uses built-in guidance and never sends contact data, map pins or photos to a provider. The assistant sends a bounded window of symptom messages after consent and removes common phone and email patterns. The model is told to avoid repair procedures, price quotes and arrival promises, responses are validated, and built-in guidance is used if the provider fails. A technician confirms the real cause.

**Check an OpenAI connection:** as an owner, open **Service settings → Test OpenAI connection** (limited to 3 tests per minute per IP; may incur API charges). From the terminal you can also run:

```bash
node -e 'const {ai,aiConfigured}=require("./src/config"); console.log({provider:ai.provider, model:ai.model, keyPresent:!!ai.key, configured:aiConfigured})'
```

Look for `provider: 'openai'`, `keyPresent: true` and `configured: true`, and restart after editing `.env`. If the app falls back to built-in guidance, check the server terminal for `[assistant] Provider request failed`.

| Terminal code | What to check |
| --- | --- |
| `provider_http_401` | The key is valid and belongs to the intended OpenAI API project |
| `provider_http_403` / `provider_http_404` | Model ID, and whether the project and key can access it |
| `provider_http_429` | API project quota, billing and rate limits |
| `TimeoutError` / `TypeError` | Network access from the Node server to the OpenAI API |
| `provider_incomplete_max_output_tokens`, `provider_empty_output`, `provider_invalid_output` | Try a Responses API model that gives short answers, such as `gpt-5.4-mini` |

### Email status updates (Resend)

Add a sending key and a sender on a verified domain to `.env`, then restart:

```dotenv
RESEND_API_KEY=your-resend-sending-key
NOTIFICATION_FROM=updates@your-verified-domain.com
```

- Use a plain email address for `NOTIFICATION_FROM` and keep `PUBLIC_BASE_URL` set to the address customers open.
- The consent option appears once both settings exist. Customers opt in and enter an email in the contact step; each real staff status change queues an email, and customers can stop updates from the tracking page.
- A worker checks every 5 seconds, processes one job at a time per request, and retries temporary failures up to 4 attempts within a 23-hour window. Owners and dispatchers can retry a failed job.
- **Check delivery** (owner/dispatcher) reads the latest provider event using Resend's read-only API. It needs a **Full access** key; a Sending-only key can send but cannot look up events. A check is limited to once per email every 30 seconds.
- "Accepted by email service" means the provider accepted the message. It does not prove inbox delivery or that it was read.

### SMS status updates (Twilio)

SMS needs your own Twilio account and an SMS-capable sender. It stays disabled until you add the optional SMS variables, and existing requests are not enrolled automatically. New requests can opt in separately; staff and assigned-technician status changes queue an SMS to the callback number, and customers can stop updates from private tracking. Uncertain provider outcomes show as Unknown and are never resent automatically. Setup and live tests: [docs/SMS_SETUP.md](docs/SMS_SETUP.md).

### Photo scanning (ClamAV)

Set `CLAMAV_HOST` and `CLAMAV_PORT` to enable scanning, and keep the daemon private. Image signatures are validated and images are re-encoded whether or not ClamAV is configured.

---

## Version History and Feature Guide

| Version | Highlights |
| --- | --- |
| **2.8** | Bill payment status, appointment booking, customer accounts and service history |
| **2.7** | Downloadable PDF bills, customer ratings and feedback, consented SMS updates |
| **2.6** | Technician sign-in, estimated arrival time, email delivery lookup |
| **2.5** | Technician workload panel, queue sorting, report charts |
| **2.4** | Queue filter by technician, assignment history, customer name/phone search |
| **2.3** | Technician assignment, consented email updates, reports and CSV |
| **2.2** | Saved queue filters and page, new-request alerts, owner OpenAI connection test |

### Release verification

Version 2.8 passed 68 automated tests on temporary real MongoDB databases, a production build, and desktop/mobile browser checks. Version 2.7 passed 55 tests. The production dependency audit reported no known advisories at verification. Provider responses in tests are simulated with synthetic credentials; live AI, email and SMS delivery must be tested with your own accounts. No real payments, calendar invitations, paid SMS or customer messages were sent.

---

## API Overview

The browser gets a session cookie and a CSRF token from `GET /api/bootstrap`, then sends the token in `X-CSRF-Token` on state changes. Requests go to the same origin as the page.

| API | Purpose |
| --- | --- |
| `GET /api/health`, `GET /api/bootstrap` | Database health and public app configuration |
| `POST /api/location/check`, `POST /api/chat/analyze` | Service-area match and symptom guidance |
| `POST /api/photos`, `DELETE /api/photos/:id`, `POST /api/requests` | Session-bound draft photos and request submission (uses `X-Draft-Key`, plus `X-Photo-Key` for uploads) |
| `POST /api/requests/lookup`, `POST /api/requests/privacy` | Private tracking and customer data actions |
| `/api/admin/*` | Staff sign-in, queue, status edits, photos, business configuration and audit; access depends on role |

---

## Data and Maintenance

- MongoDB stores requests, status history and attached images together. Drafts expire after 3 hours. Staff sessions are stored in MongoDB and expire after 2 idle hours. Staff routes are role-checked on every request.
- Deleting a request removes the active record and its photos. Backups and WhatsApp copies follow their own retention.

### Import older SQLite data

If you have a legacy SQLite database and its photo folder, stop the old app, use its backup script to prepare a consistent standalone database, and keep the original backup. Set `MONGODB_DB` to a **fresh name** before starting GariSeba, seeding or creating accounts.

```powershell
npm.cmd run import:sqlite -- "C:\Backups\lagbo-naki.db" "C:\Backups\uploads"
```

The importer transfers requests, status history, photos, tracking hashes, staff hashes and roles, service areas, pricing, settings and audit entries. Drafts and sessions start fresh. Verify imported records and tracking keys before opening the app to customers. Legacy passwords longer than 72 bytes require a reset.

### Backup

Install [MongoDB Database Tools](https://www.mongodb.com/try/download/database-tools), then run:

```powershell
npm.cmd run backup
```

The compressed archive includes app collections and photos (not active sessions). Backups contain private customer data: restrict access and test restoring into a separate empty database using [mongodump](https://www.mongodb.com/docs/database-tools/mongodump/) and [mongorestore](https://www.mongodb.com/docs/database-tools/mongorestore/).

### Public deployment checklist

- Set `NODE_ENV=production`, the real HTTPS `PUBLIC_BASE_URL`, persistent secrets, an authenticated MongoDB and the host's bind address.
- Set `TRUST_PROXY_HOPS` only when your HTTPS proxy is known and overwrites forwarded headers.
- Build on the deployment machine with dev dependencies installed, then run `npm start` behind HTTPS.
- Review business hours, pricing, area keywords, the privacy policy and the inherited WhatsApp number before accepting public requests.
- With multiple app instances, plan shared rate limiting. Location checks use configured text keywords plus customer confirmation.

---

## Testing and Troubleshooting

```powershell
npm.cmd run test:unit
npm.cmd test
npm.cmd audit
```

`npm test` uses a randomly named temporary database on the configured MongoDB server (set `MONGODB_TEST_URI` for a separate test server) and removes only its own databases.

| Symptom | Check |
| --- | --- |
| Cannot start GariSeba | Start MongoDB, then verify the local port or Atlas credentials and IP access |
| Port is already in use | Stop the other process, or set another `PORT` in `.env`, restart, and use the matching URL |
| Page asks for a build | Run `npm run build` before `npm start`, or open the Vite URL from `npm run dev` |
| Staff sign-in fails | Check the username and configured database; after lockout, wait or reset the account from the CLI |
| Assistant uses built-in guidance | Check the provider, key, model ID, a server restart, and the customer's opt-in |

The ZIP contains source code, a dependency lockfile and documentation; configure the environment locally before use. Planned work includes business confirmation, a staging deployment and live provider checks. Automatic WhatsApp delivery, real-time dispatch and payment processing remain future features.

---

## References

- [Node.js downloads](https://nodejs.org/en/download)
- [MongoDB Community on Windows](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-windows/)
- [MongoDB Database Tools](https://www.mongodb.com/try/download/database-tools)
- [Resend: send email](https://resend.com/docs/api-reference/emails/send-email)
- [Resend: domain verification](https://resend.com/docs/dashboard/domains/introduction)
- [Resend: retrieve sent email](https://resend.com/docs/api-reference/emails/retrieve-email)
- [Resend: email events](https://resend.com/docs/dashboard/emails/manage-emails)
- [Resend: API keys](https://resend.com/docs/dashboard/api-keys/introduction)
