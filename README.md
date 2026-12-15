# ARSO — AI Administrator for a Children's Club

**[Описание проекта на русском](README.ru.md)** | [Technical review guide](docs/REVIEW_GUIDE.md)

**Portfolio project · Functional prototype · Under active development**

ARSO is a modular AI-assisted administration system for a children's educational club. It processes Telegram messages, identifies user intent, routes tasks to specialized n8n workflows, and uses PostgreSQL for deterministic data operations.

> **Project status:** tested on staging data. Not production-ready or intended for processing real customer data without additional review, testing, and operational hardening.

## Tech stack

- **n8n Community (self-hosted)** — orchestration, branching, API calls, and subworkflows
- **PostgreSQL** — clients, children, applications, enrollments, payment ledger, and lesson balances
- **JavaScript / SQL** — parsing, validation, and database operations
- **Cloud.ru Foundation Models / GigaChat** — natural-language intent and parameter extraction
- **Telegram Bot API** — client and administrator chat interface
- **Docker / Docker Compose** — local deployment

## Architecture

```mermaid
flowchart TD
    TG[Telegram message] --> ORCH[n8n: main orchestration]
    ORCH --> CLASS[Intent classification]
    CLASS --> INFO[INFO Agent]
    CLASS --> APP[APPLICATION Agent]
    CLASS --> STATE[STATE Agent]
    CLASS --> ADMIN[ADMIN Agent]
    INFO --> DB[(PostgreSQL)]
    APP --> DB
    STATE --> DB
    ADMIN --> DB
    ORCH --> CTX[Conversation context]
    INFO --> RESP[Validated response]
    APP --> RESP
    STATE --> RESP
    ADMIN --> RESP
    RESP --> TG
    LLM[Cloud.ru / GigaChat] -. language interpretation .-> CLASS
    LLM -. language interpretation .-> INFO
    LLM -. language interpretation .-> APP
    LLM -. language interpretation .-> STATE
    LLM -. language interpretation .-> ADMIN
```

**Design principle:** The LLM interprets messages and extracts structured parameters; workflow logic and SQL perform data validation and database mutations. Administrative access checks and client ownership checks are implemented outside the LLM.

## Functional scenarios

| Area | Examples | Current status |
| --- | --- | --- |
| Information | Class prices and direction inquiries | Tested |
| Applications | Create an application through a multi-turn Telegram dialog | Tested |
| Enrollment | Enroll a child from an application; ask for the group when missing | Tested |
| Payments | Record a payment and credit a lesson balance | Tested with staging data |
| Balances | Return the remaining number of lessons for an enrolled child | Tested |
| Authorization | Reject client admin commands and hide other clients' application/balance information | Tested scenarios; not a full security audit |
| Attendance, scheduling, payroll | Domain logic and planned/ongoing modules | Development / validation ongoing |

The lesson balance is calculated from a **lesson ledger**, including credits and debits. Missing information is handled through a pending-clarification context, allowing the system to resume a previous operation.

### Example dialog

```text
Administrator: Enroll the child from application #17.
Bot: Which group? [available groups]
Administrator: Children — Year 1
Bot: Child successfully enrolled.

Administrator: Record payment for 8 English lessons.
Bot: Payment recorded. 8 lessons credited.

Parent: How many lessons are left?
Bot: 8 lessons remain.
```

*Illustrative English translation of staging test scenarios; not a live transcript.*

## Repository contents

The repository now includes **9 sanitized n8n workflow exports (220 nodes)** intended for technical review.

- [Workflow directory](workflows/) — all nine exported agent/orchestrator workflows
- [Workflow import notes](workflows/README.md) — sanitization and configuration requirements
- [Technical review guide](docs/REVIEW_GUIDE.md) — architecture and suggested reading order
- [Publication review](docs/PUBLICATION_REVIEW.md) — precautions and static validation results
- [Environment template](.env.example) — placeholders only, no real secrets

**Not yet included:** PostgreSQL schema/migrations, a complete runnable Docker Compose configuration, a demo video and screenshots. Those items are needed for a fully reproducible deployment.

## Security and reproducibility

- No live API tokens, passwords, session identifiers, real customer records, or credential exports should be committed.
- n8n workflow exports must be reviewed: some nodes can contain hard-coded credentials, headers, URLs, or embedded example data.
- Any future sample dataset should be synthetic and clearly marked.
- Role checks, ownership restrictions, and payment idempotency require continued validation before production use.
- **The exported workflows are sanitized but not directly runnable; database migrations, deployment configuration and credential rebinding are still required.**

## What this project demonstrates

- Building modular, multi-step LLM workflows
- Integrating LLM APIs, Telegram, and PostgreSQL through n8n
- Managing clarification state across messages
- Separating probabilistic language processing from deterministic business logic
- Debugging real workflow failures with execution logs and SQL verification

---

**Русский:** ARSO — модульная система ИИ-администрирования детского клуба на базе n8n, PostgreSQL, GigaChat, Telegram и Docker. Реализуются заявки, зачисления, оплаты, остатки занятий и разграничение доступа. Проект является тестируемым прототипом, а не готовым промышленным решением.
