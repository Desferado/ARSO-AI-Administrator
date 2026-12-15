# ARSO — sanitized n8n workflow exports

This directory contains **nine workflow definitions (220 nodes)** from the ARSO prototype. They are provided for technical review and **cannot be imported as a working system without reconfiguration**.

| File | Workflow |
| --- | --- |
| [01-main-orchestrator.json](01-main-orchestrator.json) | Main Telegram dialogue and routing |
| [02-info-agent.json](02-info-agent.json) | Information questions |
| [03-application-agent.json](03-application-agent.json) | Applications and intake |
| [04-state-agent.json](04-state-agent.json) | Balances, application status |
| [05-admin-agent.json](05-admin-agent.json) | Administrative operations |
| [06-multi-task-executor.json](06-multi-task-executor.json) | Multiple-intent dispatch |
| [07-finalize-response.json](07-finalize-response.json) | Response handling and clarification context |
| [08-lesson-lifecycle.json](08-lesson-lifecycle.json) | Scheduled lesson lifecycle |
| [09-global-error-handler.json](09-global-error-handler.json) | Error notifications |

## What has been sanitized

Credential references; Telegram admin ID; local workflow, Data Table, webhook and instance IDs; pinned execution data; example phone numbers. All exported workflows are **inactive**. The structure, JS/SQL logic, and public model API endpoint are preserved.

## Changes retained

The STATE Agent includes the `е/ё` matching improvement in its parent balance lookup. The ADMIN Agent includes deterministic matching of an administrator's selected group against pending candidates.

## Import prerequisites

Recreate credentials for Telegram, PostgreSQL, and Cloud.ru; rebind subworkflows and the `ARSO Dialog Context` Data Table; provide an administrator ID; initialize the PostgreSQL `arso` schema. The schema migration and a ready-to-run Compose configuration are **not included**.

No production suitability or complete security assurance is claimed.
