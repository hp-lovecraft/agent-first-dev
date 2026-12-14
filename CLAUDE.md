# HelpDesk
 
Maintenance ticket system for residential properties. Residents submit tickets;
staff work them from team queues. Multi-tenant: every row belongs to a property.
 
Read this file before every task. When a rule here conflicts with a request,
ask me instead of guessing.
 
## Architecture
 
- `web/` Next.js (App Router), deployed to Vercel.
  Server components by default; client components only for interactivity.
- `api/` .NET 8 minimal API, deployed to AWS Lambda.
  One folder per feature: `api/Features/<Name>/` holds the endpoints, service,
  repository and models for that feature.
- `db/` SQL Server.
  - All data access goes through stored procedures in `db/procs/`.
  - Schema changes are migrations in `db/migrations/`, one per change, numbered.
- `api.Tests/` xUnit tests, mirroring `api/Features/<Name>/`.
- `web/e2e/` Playwright end-to-end tests.
- `docs/specs/` one spec per feature: story, acceptance criteria, non-goals,
  data and API design.
 
Business rules (routing, priorities, deadlines) live in the database or the API.
The UI displays them; it never recalculates or hard-codes them.
 
## Commands
 
| Task | Command |
| --- | --- |
| API tests | `dotnet test api.Tests` |
| Web unit tests | `npm test --prefix web` |
| End-to-end tests | `npm run e2e --prefix web` |
| Lint and types (web) | `npm run lint --prefix web && npm run typecheck --prefix web` |
| Run locally | `dotnet run --project api` and `npm run dev --prefix web` |
 
Before saying a task is done, run the tests for every project you changed and
report the result.
 
## Conventions
 
- **Errors:** RFC 7807 problem details. Validation errors list each field:
  `{ "errors": { "category": ["Category is required"] } }`.
- **Dates:** UTC in the database and the API (ISO 8601 with `Z`); local time
  only in the UI.
- **Auth:** every endpoint has `[Authorize]` and filters by `PropertyId` from
  the user's claims. A record from another property returns 404, never 403,
  so its existence is not revealed.
- **Naming:** C# PascalCase; TypeScript camelCase; SQL procedures
  `sp_<Entity>_<Action>` (for example `sp_Ticket_Create`).
- **Text:** every label and message exists in English and Spanish
  (`web/messages/en.json`, `web/messages/es.json`). No hard-coded UI text.
- **Accessibility:** WCAG 2.2 AA. Every input has a label, everything works by
  keyboard, errors are announced, contrast is at least 4.5:1.
 
## API contracts
 
Each endpoint is defined in its spec before it is built: method and path, who
may call it, request and response bodies, and every error status. Build to the
contract exactly. If the contract seems wrong, ask; do not change it on your own.
 
Never rename or remove a field in a response that the web or mobile app reads.
Add the new field, keep the old one, and tell me.
 
## How we work on a feature
 
1. **Read the spec** in `docs/specs/`. If an acceptance criterion is ambiguous
   or can't be tested, ask me before doing anything else.
2. **Write the tests first** (see Testing). Run them and show me they fail.
3. **Plan before code.** List every file you will create or change, in order,
   with one line each. Wait for my approval.
4. **Implement in slices:** database, then API, then UI. Commit after each
   slice with its tests passing. Stop after each slice so I can review it.
5. **Finish with a report:** each acceptance criterion with the test(s) that
   prove it, the commands you ran and their results, and anything you were
   unsure about.
 
Keep changes inside the scope of the spec. List anything else you noticed as a
suggestion; don't fix it unasked.
 
## Testing
 
- Specs list acceptance criteria as numbered rules (AC1, AC2, ...).
- Every acceptance criterion gets at least one test. Put the AC number in the
  test name, e.g. `AC5: Water leak is Urgent, due in 4 hours`.
- Write the tests before the implementation, and show me they fail for the
  right reason.
- Test behavior (inputs and outputs), not internal details. Assert the real
  outcome: read the saved row back, check the exact value. A status code alone
  is not enough.
- Cover the error and permission cases, not only the happy path.
- Prefer one table-style test with many input/output rows over many
  copy-pasted tests.
- **Never edit or delete an existing test to make it pass.** Ask me.
- Where tests go:
  - Business rules and calculations: unit tests.
  - Endpoints, auth, stored procedures: integration tests in `api.Tests/`.
  - Critical user journeys only: Playwright tests in `web/e2e/`.
 
## Bugs
 
- Before fixing a bug, write a test that reproduces it and show me it fails.
- Name it after the bug, e.g. `regression: change was given on a card overpayment`.
- The fix is done when that test passes and no other test broke.
 
## Security
 
- SQL is always parameterized, and called through stored procedures.
  Never build SQL by concatenating strings.
- Validate every input on the server, even if the UI already validates it.
- No secrets in code, config files or logs. Secrets come from environment
  variables or AWS Secrets Manager.
- Never log passwords, tokens, or residents' personal data.
- Model output (LLM features) is untrusted input: validate it against a schema
  before using it, and never let it build SQL or trigger an action without a
  person's approval.
 
## Performance
 
- No N+1 queries: load related data in one query or one procedure.
- Every list endpoint is paged on the server, with a maximum page size.
- A new query that filters or sorts gets an index; mention it in the plan.
 
## Never
 
- Edit a migration that has already been applied. Write a new one.
- Add a NuGet or npm package without asking.
- Concatenate SQL.
- Hard-code business rules (deadlines, priorities, routing) in the UI.
- Edit or delete a test to make it pass.
- Commit to `main`. Work on a feature branch.
- Change files outside the task's scope without asking.
 
## Lessons learned
 
Rules added after the agent repeated a mistake. Add new ones here, with the date.
 
- 2026-12: Deadlines and other business rules come from the database or the API.
  Never hard-code them in the UI. (The 4-hour countdown was hard-coded once.)
 
