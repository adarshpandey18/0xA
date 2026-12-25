**Definition:** This note shows how class relationships become tables.

|Class design|Table design|
|---|---|
|Entity|One table with a primary key|
|Value object (`Address`)|Columns in the same table (`@Embeddable`)|
|One-to-many|Foreign key on the "many" side|
|Many-to-many|Join table|
|Many-to-many with extra data|Join table becomes its own entity|
|Enum|Text column (`EnumType.STRING`)|
|Composition|Foreign key + delete child with parent|

- Avoid `EnumType.ORDINAL`. It saves the position number, so changing the enum order breaks old data.

## **Inheritance: 3 Options in JPA**

|Option|Good|Bad|
|---|---|---|
|`SINGLE_TABLE`|Fast, no joins|Many empty columns|
|`JOINED`|Clean tables|Joins on read|
|`TABLE_PER_CLASS`|Simple single tables|Slow when you query the parent type|

## **Example: Movie Booking**

```mermaid
erDiagram
    MOVIE ||--o{ SHOW : has
    SCREEN ||--o{ SHOW : hosts
    SCREEN ||--|{ SEAT : contains
    SHOW ||--o{ BOOKING : receives
    BOOKING ||--|{ BOOKING_SEAT : includes
    SEAT ||--o{ BOOKING_SEAT : used_in
    BOOKING_SEAT {
        bigint booking_id FK
        bigint show_id FK
        bigint seat_id FK
    }
```

- `UNIQUE (show_id, seat_id)` on `BOOKING_SEAT` stops double booking. Delete the row when a booking is cancelled.

## **Common Problems**

- **N+1 queries:** 1 query for orders + 1 query per order for items. Fix with `JOIN FETCH` or `@EntityGraph`.
- **Missing index:** add one on columns used in `WHERE` and `JOIN`.
- **Price changes later:** copy the price into `order_item`. Don't read it from `product` for old orders.

**Remember:** Classes are designed for behaviour. Tables are designed for storage. They need not match one-to-one.
