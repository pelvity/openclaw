---
name: tutor-lesson-review
description: Interactive confirmation workflow for detected lessons with user
---

# tutor-lesson-review

## Objective

Present unconfirmed lessons to the user for interactive review and confirmation. Get explicit approval before finalizing any lesson record.

## Workflow

### Step 1: Fetch Unconfirmed Lessons

```sql
SELECT id, date, student, subject, price, evidence.source, evidence.message_id, notes
FROM lesson
WHERE (is_confirmed != true OR is_confirmed IS NONE)
  AND (is_rejected != true OR is_rejected IS NONE)
  AND evidence.message_id != NONE
ORDER BY student, date;
```

Skip records without evidence (no proof message).

### Step 2: Present to User via Telegram

Send a structured message to Art with each detected lesson:

Format:

```
📚 Студент — ДД.ММ (день) ГГ:ХХ
Предмет | Price PLN
Доказ: [message context]
```

Present all detected lessons in ONE message. Use buttons/actions when available, otherwise ask for simple text replies:

- "✅ Confirm" — marks lesson as confirmed
- "❌ Reject" — marks as rejected
- Reply with lesson numbers to confirm/reject

### Step 3: Process Response

On confirm:

```sql
UPDATE lesson:XXX SET is_confirmed = true;
```

On reject:

```sql
UPDATE lesson:XXX SET is_rejected = true;
```

### Step 4: Time Handling

- Chat timestamps in CRM are UTC
- Display in Europe/Warsaw time (UTC+2)
- Day names in Ukrainian

## Notes

- Group by student (all lessons for one student together)
- Order by date (oldest first)
- Don't mix students in one batch
- Update DB immediately after each confirmation/rejection
