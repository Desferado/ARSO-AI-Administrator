# Technical review guide

## Recommended reading order

1. [Main orchestrator](../workflows/01-main-orchestrator.json): Telegram entrypoint, context, classifier and routing.
2. [ADMIN Agent](../workflows/05-admin-agent.json): handling enrollment, payment and administrator operations.
3. [APPLICATION Agent](../workflows/03-application-agent.json): creating an application and handling clarification.
4. [STATE Agent](../workflows/04-state-agent.json): reading balances and application statuses with client ownership restrictions.
5. [Finalize Response](../workflows/07-finalize-response.json): canonical outcome and pending clarification lifecycle.
6. [Lesson Lifecycle](../workflows/08-lesson-lifecycle.json): scheduled automatic lesson maintenance.
7. Other workflows: INFO, MULTI, global error handler.

## Architectural decisions

- LLM responses are parsed and validated; LLM output alone is not authoritative for permissions or financial state.
- The n8n workflow and PostgreSQL perform state transitions.
- Multi-turn dialogs preserve unresolved parameters as pending clarification.
- Ledger entries drive the lesson balance rather than trusting a model-generated number.
- Client balance queries include database-level ownership filters.

## Observed staging tests

- Child application created and enrolled, with administrator clarification of the target group.
- Registration of an 8-lesson payment.
- Balance before payment returned zero.
- Client could read their own balance with both `е` and `ё` spellings after correction.
- Cross-client requests for balance and application details were not fulfilled in the tested scenarios.

These tests do not establish end-to-end production readiness. No complete synthetic database migration or live demo credentials are provided.
