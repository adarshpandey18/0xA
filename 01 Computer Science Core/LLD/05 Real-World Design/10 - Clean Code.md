**Definition:** Clean code is code that another person can read and change without fear.

## **Names**

|Bad|Good|
|---|---|
|`int d;`|`int daysLeft;`|
|`process()`|`sendInvoice()`|
|`flag`|`isPaid`|
|`list1`|`unpaidOrders`|

## **Methods**

- Do one thing.
- Keep them short enough to read without scrolling.
- Prefer 0–3 parameters.
- Return early, so code is not deeply nested.
- A method named `getX` should not change data.

```java
// Before
if (user != null) {
    if (user.isActive()) {
        if (cart.hasItems()) {
            placeOrder(user, cart);
        }
    }
}

// After
if (user == null || !user.isActive()) return;
if (!cart.hasItems()) return;
placeOrder(user, cart);
```

## **Comments**

- Say **why**, not what. The code already says what.
- Good: `// Vendor rejects weights below 0.1 kg`
- Bad: `// add 1 to i`
- Delete commented-out code. Git has it.

## **Other Habits**

- No magic numbers: `MAX_RETRIES`, not `3`.
- Return an empty list, not `null`.
- Same style in the whole project. Let a tool format it.
- Leave the code a little better than you found it.

**Remember:** Code is read many more times than it is written.
