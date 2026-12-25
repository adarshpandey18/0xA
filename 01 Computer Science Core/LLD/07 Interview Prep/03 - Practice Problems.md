Try each one alone for 45–60 minutes **before** reading any solution.

## **Solved in These Notes**

|Problem|Main idea|
|---|---|
|[[01 - Tic Tac Toe LLD]]|O(1) win check|
|[[02 - Snake and Ladder LLD]]|Turn queue|
|[[03 - Parking Lot LLD]]|Strategy, atomic spot|
|[[04 - Vending Machine LLD]]|State|
|[[05 - LRU Cache LLD]]|Map + linked list|
|[[06 - Rate Limiter LLD]]|Algorithms, per-user lock|
|[[07 - Logger LLD]]|Appenders, async|
|[[08 - Elevator LLD]]|LOOK rule, dispatcher|
|[[09 - Splitwise LLD]]|Split Strategy, balances|
|[[10 - Movie Ticket Booking LLD]]|Seat hold|
|[[11 - Notification Service LLD]]|Registry, retry|
|[[12 - Pub-Sub Message Queue LLD]]|Log + offset|
|[[13 - Chess LLD]]|Polymorphism|
|[[14 - ATM LLD]]|State, notes|
|[[15 - Multi-Carrier Shipping LLD]]|Adapter, parallel calls|
|[[16 - Hotel Management LLD]]|Date overlap|

## **Try Yourself (hints only)**

|Problem|Hints|
|---|---|
|**Library Management**|`Book` (title) vs `BookCopy` (real item); fine rule = Strategy; waiting list = Observer|
|**Car Rental**|Date overlap; price Strategy; vehicle status|
|**Food Delivery**|Order states; assign rider = Strategy; menu price copied into the order|
|**Ride Booking**|Trip states; driver match = Strategy; one driver must not get two trips (atomic)|
|**Task Scheduler**|`DelayQueue` or `PriorityQueue` by time; worker pool; repeat jobs|
|**Online Shopping Cart**|Cart vs order; coupons = Strategy or Decorator; stock with atomic update|
|**Inventory System**|Reserve → confirm → release; no negative stock|
|**File System**|Composite; path walk; `mkdir`, `ls`|
|**Text Editor**|Command for undo/redo|
|**Payment Gateway**|Adapter per bank; idempotency key; states|
|**Wallet**|Ledger entries, not only a balance; lock order for transfers|
|**Meeting Room Booking**|Time overlap; pick the smallest room that fits|
|**Key-Value Store**|TTL; transactions with a stack of changes|
|**URL Shortener (class level)**|Id generator interface; repository; expiry|
|**Online Auction**|Highest bid with atomic compare; Observer for bidders|
|**Cricket Score App**|Observer for screens; ball events|
|**Traffic Signal**|State + timer|
|**Social Feed**|Follow graph; feed order = Strategy|
|**Connection Pool**|`BlockingQueue`; timeout; Proxy to return the connection on `close()`|
|**Event Bus**|Map of event type → handlers|

## **Check Your Own Solution**

- [ ] Are requirements and limits written?
- [ ] Does each class have one job?
- [ ] No `String` types where an enum fits?
- [ ] Can I add one new type without editing old classes?
- [ ] What happens with two users at the same time?
- [ ] Does it run, with a demo?
- [ ] Could I explain each pattern choice in one sentence?
