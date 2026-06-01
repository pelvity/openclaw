---
name: tutor-lesson-detector
description: Detect unrecorded lessons by analyzing Telegram chat history from Graviton CRM
---

# tutor-lesson-detector

## Objective

When asked to detect lessons (or when the cron job triggers), read raw chat messages from the CRM and find unrecorded lesson agreements. Create draft lesson records for user confirmation.

## Workflow

### Step 1: Get Recent Messages

Query the CRM for recent chat messages in tutoring-related chats:

```sql
SELECT text, date, author, chat_id
FROM chat_message
WHERE date >= '<last-check-timestamp>' AND date < '<now>'
ORDER BY date ASC;
```

Track `last-check-timestamp` in `memory/detector-state.json` to avoid re-scanning.

### Step 2: NLP Pattern Analysis

Scan messages for lesson signals:

**Date patterns:** "08.04", "16 квітня", "сьогодні", "завтра", "this tuesday", "next Monday"  
**Subject patterns:** "математика", "math", "англ", "english", "програмування", "programming"  
**Payment patterns:** "270зл", "100зл", "370zł", "оплатив", "оплата", "przelew"  
**Intent patterns:** "Давай проведемо урок", "Буду о 16:00", "можемо зустрітись", "lesson at"

### Step 3: Cross-Reference with CRM

Match detected students against CRM student records:

- `list_students()` to get known students
- `get_student(name)` for details including Telegram identity

### Step 4: Create Draft Lessons

For each matched lesson, create a draft:

```
graviton_gateway__tutoring (action: "record_lesson", student_name, subject, date, price, currency, confirmation_evidence)
```

### Step 5: Report

Report to user (via Telegram message):

- Number of detected lessons
- Students involved
- Date range processed
- Any ambiguities (unclear dates, missing subjects)

## State Tracking

Save checkpoint to `memory/detector-state.json`:

```json
{
  "lastProcessedAt": "2026-05-22T20:00:00Z",
  "detectedCount": 3,
  "createdDrafts": 2
}
```
