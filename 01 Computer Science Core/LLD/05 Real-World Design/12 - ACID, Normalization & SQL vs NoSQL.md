**Definition:** These ideas help you choose how to store the data of your design.

## **ACID (promises of a transaction)**

|Letter|Meaning|Example|
|---|---|---|
|**Atomicity**|All steps or none|Money leaves A and enters B, or nothing happens|
|**Consistency**|Rules stay true|Foreign keys and checks still hold|
|**Isolation**|Transactions don't disturb each other|Two buyers, one item|
|**Durability**|Saved data stays after a crash|Order is still there after restart|

## **Isolation Levels (SQL standard)**

|Level|Dirty read|Non-repeatable read|Phantom read|
|---|---|---|---|
|Read Uncommitted|Possible|Possible|Possible|
|Read Committed|No|Possible|Possible|
|Repeatable Read|No|No|Possible|
|Serializable|No|No|No|

- **Dirty read:** sees data that is not committed yet.
- **Non-repeatable read:** same row, read twice, different value.
- **Phantom read:** same query, run twice, new rows appear.
- Real databases may be stricter than this table. Check the docs of your database.

## **Normalization**

- Keep each fact in one place. This avoids update mistakes.
- Copy data on purpose (denormalize) only when reads are too slow, or when history matters (price at the time of order).
- Details: [[20 - Introduction to Normalization]]

## **SQL vs NoSQL**

|SQL|NoSQL|
|---|---|
|Fixed tables, relations, joins|Flexible: document, key-value, wide-column, graph|
|Strong transactions|Depends on the product|
|Good for orders, payments, bookings|Good for sessions, catalogues, very large simple data|

- Many systems use both: SQL for orders, Redis for cache.

**Remember:** Start with SQL if data has relations and money. Choose NoSQL for a clear reason.
