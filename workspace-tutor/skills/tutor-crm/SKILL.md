---
name: tutor-crm
description: Graviton CRM interaction patterns for tutoring data — students, parents, lessons, finances
---

# tutor-crm

## Source of Truth

**Graviton CRM SurrealDB is the single source of truth.** All data is accessed via MCP tool `graviton_gateway__tutoring`.

## Available Actions

### `raw_query` — Execute SurrealQL queries

Use for any data retrieval:

```sql
-- Get all active students
SELECT * FROM student WHERE status = 'active';

-- Get lessons for date range with confirmation status
SELECT * FROM lesson WHERE date >= '2026-05-01' AND date < '2026-06-01';

-- Get chat messages for lesson detection
SELECT text, date, author FROM chat_message
WHERE date >= '2026-05-20' AND date < '2026-05-23'
ORDER BY date ASC;

-- Get student with parents
SELECT *, parents FROM student WHERE name CONTAINS 'Artem';

-- Get financial summary
SELECT subject, price, currency, payment_status FROM lesson
WHERE date >= '2026-05-01' AND date < '2026-06-01';
```

### `record_lesson` — Create a new lesson record

```json
{
  "student_name": "Artem",
  "subject": "Math",
  "date": "2026-05-22",
  "price": 270,
  "currency": "PLN",
  "confirmation_evidence": "chat_message:msg_id_here"
}
```

### `get_student(student_name)` — Get student details

Returns student info with parent relationships.

### `get_contextual_history(message_id)` — Get surrounding chat context

Retrieves messages before/after a specific message for evidence verification.

### `list_students` — List all students

Returns student names, statuses, and linked parents.

## Update Patterns

```sql
-- Confirm a lesson
UPDATE lesson:XXX SET is_confirmed = true;

-- Reject a lesson
UPDATE lesson:XXX SET is_rejected = true;

-- Update payment status
UPDATE lesson:XXX SET payment_status = 'paid';
```

## Notes

- Timestamps in CRM are UTC. Convert to Europe/Warsaw (UTC+2) for display.
- Currency is PLN or UAH — display appropriately.
