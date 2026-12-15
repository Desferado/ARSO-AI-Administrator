# Portfolio export — publication review

Nine n8n JSON exports have been prepared for code review. Original exports remain unchanged.

## Sanitized items

- 47 n8n credential reference objects removed (names and IDs)
- 7 occurrences of a hard-coded administrator Telegram ID replaced by a placeholder
- 10 local subworkflow references replaced by `RELINK_*` placeholders
- 6 Data Table references replaced by `RELINK_ARSO_DIALOG_CONTEXT`
- Workflow/instance metadata, webhook identifiers and pinned execution results removed
- Example telephone numbers in LLM prompt examples replaced by dummy values
- All exported workflows set to `active: false`

## Verification

A static JSON parse and structural inspection was performed. The nine files were subsequently fetched from GitHub and checked for presence, node counts, inactive state, credential reference removal, and absence of known test and administrator Telegram identifiers.

**This is not a comprehensive secrets scan, security audit, or execution test.** Before making the repository public, manually inspect the code, SQL, external URLs, sample data, and Git history.

## Environment-specific requirements

- n8n Community and compatible node versions
- Telegram Bot API credentials
- PostgreSQL with an appropriate `arso` schema and sanitized dataset
- Cloud.ru Foundation Models API credentials
- Imported and re-linked subworkflows
- Re-created and re-linked `ARSO Dialog Context` Data Table
- Locally configured administrator identity
- Additional security and regression testing before real client data is introduced

## Synchronization

The uploaded STATE Agent export already contained the tested `е/ё` name-matching SQL change, and the ADMIN Agent export contained the pending-group choice fix. These versions were used in the portfolio copies.
