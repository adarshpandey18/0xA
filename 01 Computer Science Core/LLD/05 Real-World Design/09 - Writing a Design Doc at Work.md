**Definition:** A design doc is a short note written **before** coding a big change, so the team can find problems early.

## **When to Write One**

- Work takes more than a few days.
- It changes a database, a public API, or many modules.
- There is more than one good way to do it.

## **Template (copy this)**

```
# Title
Author, date, status (draft / approved)

## 1. Problem
What is wrong now? Who is affected? Any numbers?

## 2. Goals and Non-Goals
What we will do. What we will NOT do.

## 3. Current Design
How it works today (one diagram).

## 4. New Design
- Class diagram
- Main flow (sequence diagram)
- API changes
- Database changes

## 5. Other Options
Option, good, bad, why not chosen.

## 6. Failure Cases
Timeout? Duplicate request? Two users at once?

## 7. Tests, Rollout and Rollback
Tests, feature flag, data migration, how to go back.

## 8. Open Questions
```

## **LLD Review Checklist**

- [ ] Does each class have one clear job?
- [ ] Can the next likely feature be added without editing many files?
- [ ] Is shared data safe with many threads **and** many servers?
- [ ] Is each outside call protected by a timeout?
- [ ] What happens if the same request comes twice?
- [ ] Are old data and old API users still supported?
- [ ] Are there logs and metrics to see problems?
- [ ] Can it be tested without real vendors?
- [ ] Is there a simpler design?

**Remember:** The "Other Options" part matters most. It shows you compared choices.
