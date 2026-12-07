# Gmail Manager EC2

**An AI-assisted, event-driven email management backend built with Python, Flask, Google APIs and cloud services.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS_EC2-Legacy-FF9900?style=flat-square)
![Status](https://img.shields.io/badge/Deployment-Decommissioned-lightgrey?style=flat-square)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

> **Project status:** This repository preserves a previously developed cloud-hosted email management backend. The original AWS EC2 infrastructure has been decommissioned, and automatic deployment is intentionally disabled. The project is retained as an engineering portfolio and reference implementation, not an active hosted service.

## Overview

Managing an inbox manually involves repetitive classification, attachment organization and synchronization across services. Gmail Manager EC2 explores how these tasks can be automated through a backend that reacts to Gmail notifications, processes email content and coordinates AI inference with cloud storage.

Instead of continuously polling the entire inbox, the application uses Gmail push notifications and history identifiers to retrieve mailbox changes. It combines Google OAuth 2.0, AI-assisted classification, MIME parsing, database persistence and a historical AWS deployment pipeline in one Python service.

## Key features

| Capability | Implementation |
| --- | --- |
| Event-driven email ingestion | Gmail API watch notifications delivered through Google Cloud Pub/Sub |
| Incremental synchronization | Gmail History API and persisted history checkpoints |
| AI-assisted categorization | Groq-hosted LLM inference and predefined Gmail labels |
| Email content processing | Plain-text and HTML extraction, recursive MIME traversal and Base64 decoding |
| Attachment management | Google Drive uploads and storage of attachment references |
| Mailbox state synchronization | Handling message additions, deletions, label changes and unread status |
| Persistent storage | MongoDB collections for processed emails, classification records and history state |
| Scheduled watch renewal | APScheduler background job scheduled every six hours |
| Legacy cloud deployment | GitHub Actions, SSH/SCP, AWS EC2 and PM2 |

The original implementation also contains an experimental authentication-code handling component backed by Firebase Realtime Database. This is a sensitive legacy integration and should not be enabled for real accounts without a dedicated security and privacy review.

## System architecture

```mermaid
flowchart TD
    Gmail[Gmail API] --> PubSub[Google Cloud Pub/Sub]
    PubSub --> Webhook[Flask notification endpoint]
    Webhook --> History[Gmail History API]
    History --> Processor[Email processing pipeline]
    Processor --> MIME[MIME and content parsing]
    MIME --> AI[Groq inference]
    AI --> Labels[Gmail label updates]
    MIME --> Drive[Google Drive attachments]
    Processor --> Mongo[(MongoDB)]
    AI --> Firebase[(Firebase legacy integration)]
    Scheduler[APScheduler] --> Gmail
    OAuth[Google OAuth 2.0] -.-> Gmail
    OAuth -.-> Drive
```

The diagram represents logical integrations in the source code, not a currently running deployment.

### Processing lifecycle

1. Gmail publishes a mailbox-change notification to a configured Pub/Sub topic.
2. The Flask webhook decodes the notification and reads its history identifier.
3. The service retrieves incremental mailbox changes using the stored checkpoint.
4. New messages are parsed, classified where applicable, and persisted; attachments are uploaded to Drive when present.
5. Existing records are updated for deletions, label changes and unread-state changes.
6. The history checkpoint is advanced after successful processing of detected changes; detected failures can leave the checkpoint unchanged for retry.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Backend | Python, Flask, Waitress |
| AI inference | Groq Python SDK, historical Gemma 2 model configuration |
| Google integrations | Gmail API, Drive API, Cloud Pub/Sub, OAuth 2.0 |
| Data storage | MongoDB (PyMongo), Firebase Admin SDK |
| Content parsing | Beautiful Soup, lxml, Python standard library |
| Scheduling | APScheduler |
| Configuration | python-dotenv |
| Historical infrastructure | AWS EC2 (Ubuntu), PM2, GitHub Actions |

## Repository structure

```text
Gmail_manager_EC2/
├── .github/
│   └── workflows/
│       └── deploy.yml       # Disabled-by-default legacy deployment workflow
├── app.py                   # Flask backend and email processing logic
├── oauth_mail_creds.py       # Google OAuth authentication helper
├── test.py                  # Historical manual diagnostics and experiments
├── requirements.txt         # Pinned Python dependencies
├── .gitattributes           # Git file attributes
├── .gitignore                # Local file exclusions
├── LICENSE                   # MIT License
└── README.md                 # Project documentation
```

## API reference

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/` | Basic service status; initializes the request-scoped database client |
| `POST` | `/get-gmails` | Receives a Pub/Sub-style notification and processes Gmail history |
| `GET` | `/health-check` | Basic HTTP liveness response |

The health endpoint is a liveness check, not a comprehensive readiness or dependency-health probe. The notification endpoint is a legacy integration and should not be exposed publicly without authentication and authorization controls.

## Data model

The application uses the MongoDB database `emails`.

| Collection | Responsibility |
| --- | --- |
| `all_emails` | Processed email records, attachment references, labels and unread state |
| `emails_nlp` | Email classification records and associated text |
| `history` | Latest stored Gmail history identifier |

## Local development

The repository is preserved in its legacy integration state. Dependency installation and static validation can be performed independently of the original EC2 instance. A live application run requires additional cloud configuration and security remediation, described below.

### Install dependencies

Use Python 3.11 or newer (the code uses `datetime.UTC`). Dependency compatibility with a particular Python version has not been independently verified.

```bash
python -m venv .venv
```

Activate the virtual environment:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# Linux / macOS
source .venv/bin/activate
```

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### Configuration reference

The source reads configuration from a local `.env` file. The following names are documented for reference; use placeholders or isolated test credentials, never real secrets in version control.

| Variable | Purpose |
| --- | --- |
| `MONGODB_URI` | MongoDB connection URI |
| `GROQ_API_KEY` | Groq inference service credential |
| `GOOGLE_AUTH_CREDS` | Google OAuth client configuration |
| `GMAIL_ATTACHMENT_FOLDER_ID` | Destination Google Drive folder identifier |
| `FIREBASE_URL` | Legacy Firebase Realtime Database URL |
| `FIREBASE_CERTIFICATE` | Legacy Firebase service account configuration |

Before restoring the application, review the account-specific Gmail label IDs, OAuth token storage path, Pub/Sub topic configuration, model availability and sensitive-data handling. The OAuth helper currently assumes a Linux-specific token path and includes credential-related debug output; these require changes for a safe, portable setup.

The application starts external integrations and its scheduler during module initialization. Do not import or run it against live accounts merely to validate repository syntax.

### Static validation

```bash
python -m pip install ruff
ruff check .
ruff format --check .
python -m py_compile app.py oauth_mail_creds.py test.py
```

If `actionlint` is installed, validate the legacy GitHub Actions workflow with:

```bash
actionlint
```

`test.py` is a historical diagnostic script that makes live Google API calls; it is not an isolated automated unit-test suite. No test coverage or performance benchmark results are claimed by this repository.

## Historical deployment

The original deployment workflow packaged the application in GitHub Actions, transferred the deployment archive to an Ubuntu EC2 instance over SSH/SCP, and managed the Python process with PM2.

The retained workflow is available at [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml).

- Pushes and pull requests do not automatically trigger deployment.
- The workflow uses a manual `workflow_dispatch` trigger.
- The deployment job is skipped unless the repository variable `ENABLE_EC2_DEPLOYMENT` is explicitly set to `true`.
- The previous infrastructure is no longer active; the workflow is retained for historical reference.

Restoring deployment would require new infrastructure, credential configuration, verified SSH host identity, dependency installation on the target host and a security review. The historical workflow should not be treated as a production-ready deployment template.

## Security and privacy considerations

Email contents, attachments, OAuth credentials and authentication codes are sensitive. This legacy implementation requires further hardening before being used with real accounts.

- Remove credential-related debug output and review repository history for exposed secrets; rotate any exposed credentials.
- Replace broad Google OAuth scopes with the least privileges required.
- Authenticate and validate incoming Pub/Sub notifications; restrict access to email data and API responses.
- Disable experimental authentication-code forwarding and review external AI processing of private email content.
- Review data retention, deletion, encryption, access controls and logging across all connected services.
- Use verified SSH host keys and a reproducible deployment process when restoring infrastructure.

## Engineering highlights

This project demonstrates practical experience with:

- Event-driven backend design and incremental synchronization with external APIs.
- Integrating LLM inference into an existing application workflow.
- OAuth-based service integration, MIME parsing and multi-service data persistence.
- Background scheduling, exception handling and historical cloud deployment automation.

## Limitations and future improvements

- Add isolated unit and integration tests using mocked Google, Groq and database clients.
- Separate application startup, configuration and business logic into independently testable modules.
- Handle Gmail history pagination, expired checkpoints, duplicate notifications and replay more comprehensively.
- Validate model output against an explicit label schema and improve classification evaluation.
- Add authenticated webhooks, structured logging, readiness checks and operational metrics.
- Replace the legacy deployment pipeline with reproducible, security-reviewed infrastructure if development resumes.

## Author

**Devansh Gupta** — Computer Science and Engineering (AI & ML)

## License

This project is licensed under the [MIT License](LICENSE).

Copyright © 2026 DevanshGupta7.

You are free to use, modify, and distribute this software under the terms of the license. The software is provided as is, without warranty.
