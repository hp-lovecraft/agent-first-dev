# Spec: Maintenance ticket submission and routing

Dec 14, 2026 · @Norden Sky

## Summary

| Field | Value |
| --- | --- |
| Project | HelpDesk (example) |
| Ticket | HD-142 |
| Status | Ready for development |
| Repo file | `docs/specs/ticket-routing.md` |

**Story:** As a resident, I submit a maintenance ticket so the right team fixes it fast.

**Context:** Today residents phone or email the office, and staff route requests by hand. Urgent problems (water leaks, no heat, lockouts) wait in the same pile as minor ones. This feature lets residents submit tickets themselves and routes each one to the right team with a deadline.

**Decisions from the stakeholder (property operations manager):** 5 categories map to 3 teams. Water leak, No heat and Lockout are always urgent. Deadlines count clock hours, not business hours. Missed deadlines show in red; escalation comes in a later phase.

## Acceptance criteria

Each rule is pass or fail, and each one gets at least one test named after its number.

**Submitting a ticket**

- **AC1** A signed-in resident can submit a ticket with a category and a description.
- **AC2** Category is required and must be one of: Water leak, No heat, Lockout, Appliance, General.
- **AC3** Description is required, 10–2,000 characters.
- **AC4** A new ticket has status Open and is linked to the resident's unit and property.
- **AC5** After submitting, the resident sees the ticket number and its due date.

**Routing and deadlines**

- **AC6** Each ticket is routed to the team mapped to its category in the routing table.
- **AC7** Water leak, No heat and Lockout tickets are Urgent, due 4 hours after creation. All others are Normal, due 72 hours after creation.
- **AC8** The server sets Priority and DueAt; values sent by the client are ignored.
- **AC9** DueAt is stored in UTC and shown in the user's local time.

**Access**

- **AC10** A resident sees only their own tickets. A ticket from another property returns 404.
- **AC11** Staff see only their own team's queue. Another team's queue returns 403.

**Staff queue**

- **AC12** The queue shows Urgent tickets first, then sorts by DueAt, oldest first.
- **AC13** Tickets past their DueAt and not Closed are flagged as overdue in red.
- **AC14** The queue shows 25 tickets per page.

**Errors**

- **AC15** Invalid input returns 400 with a message for each invalid field, shown next to that field.
- **AC16** If the save fails, the form keeps what was typed and shows "Couldn't submit, try again."

**Quality**

- **AC17** All labels and messages exist in English and Spanish.
- **AC18** The form works by keyboard only, and the page has no WCAG 2.2 AA violations in an axe scan.

## Non-goals and open questions

**Non-goals (not in this ticket):** notifications (email, SMS, push), escalation of missed deadlines, photo upload, editing or cancelling a ticket, admin screens for the routing table.

**Open questions:**

- [ ] Can a resident with more than one unit choose which unit the ticket is for? Until answered, use their primary unit.
- [ ] Should the routing table be editable by property managers in a later phase?

## Data and API design

**Table changes**

- `Ticket` gets `Category`, `Priority`, `TeamId` and `DueAt` (datetime2, UTC) columns.
- New table `CategoryRouting` (`Category`, `TeamId`, `IsUrgent`, `DueHours`) maps each category to a team and a deadline, so routing is data, not code.
- Index `(TeamId, Status, Priority, DueAt)` for the queue query.
- The migration only adds columns and a table, so the current app keeps working during rollout.

**Endpoint: `POST /tickets`** (signed-in resident)

```http
POST /tickets
{ "category": "WaterLeak", "description": "Water under the kitchen sink" }
```

```json
201 Created
{
  "ticketId": 4812, "status": "Open", "category": "WaterLeak",
  "priority": "Urgent", "teamId": 3, "unitId": "B-204",
  "createdAt": "2026-12-14T17:15:00Z", "dueAt": "2026-12-14T21:15:00Z"
}
```

**Endpoint: `GET /teams/{teamId}/queue?page=1`** (staff on that team)

Returns `200` with `{ "items": [...], "total": 57 }`, 25 items per page, Urgent first, then by `dueAt`.

**Errors (both endpoints)**

| Status | When | Body |
| --- | --- | --- |
| 400 | Invalid input | `{ "errors": { "category": ["Category is required"] } }` |
| 401 | No valid session | empty |
| 403 | Staff asking for another team's queue | empty |
| 404 | Ticket or unit from another property | empty |
| 500 | Unexpected failure | `{ "title": "Couldn't submit, try again" }` |

## Test map

The agent fills in the test names when it writes the tests; the reviewer checks that every criterion has one.

| AC | Test type | Test |
| --- | --- | --- |
| AC1 | Integration | `AC1: resident submits a ticket` |
| AC2 | Integration | `AC2: category is required and must be known` |
| AC3 | Integration | `AC3: description length 10–2,000` |
| AC4 | Integration | `AC4: new ticket is Open and linked to the unit` |
| AC5 | End-to-end | `AC5: confirmation shows number and due date` |
| AC6 | Integration | `AC6: ticket goes to the category's team` |
| AC7 | Unit + integration | `AC7: urgent categories due in 4 h, others 72 h` (table-style) |
| AC8 | Integration | `AC8: client-sent priority and dueAt are ignored` |
| AC9 | Integration + end-to-end | `AC9: DueAt stored in UTC, shown local` |
| AC10 | Integration | `AC10: other property's ticket returns 404` |
| AC11 | Integration | `AC11: other team's queue returns 403` |
| AC12 | Integration | `AC12: queue sorts urgent first, then by DueAt` |
| AC13 | Unit | `AC13: overdue flag` |
| AC14 | Integration | `AC14: queue pages of 25` |
| AC15 | Integration + end-to-end | `AC15: field errors returned and shown` |
| AC16 | End-to-end | `AC16: failed save keeps input and shows message` |
| AC17 | Unit | `AC17: every message key exists in en and es` |
| AC18 | End-to-end | `AC18: keyboard only and no axe violations` |
