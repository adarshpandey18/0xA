**Definition:** Test-Driven Development (TDD) means writing a small failing test **before** the code.

```mermaid
flowchart LR
    R["RED<br/>write a failing test"] --> G["GREEN<br/>write simple code to pass"]
    G --> B["REFACTOR<br/>clean the code"]
    B --> R
```

## **Example: Shipping Fee**

Rule: free from ₹500, else ₹40.

```java
// Step 1 (RED): test first. It fails, because ShippingFee does not exist.
@Test
void freeFrom500() {
    assertEquals(0, new ShippingFee().forOrder(500));
}

@Test
void chargedBelow500() {
    assertEquals(40, new ShippingFee().forOrder(499));
}

// Step 2 (GREEN): the simplest code that passes
class ShippingFee {
    int forOrder(int amount) { return amount >= 500 ? 0 : 40; }
}

// Step 3 (REFACTOR): give names to 500 and 40, run tests again
```

## **Good Test Shape: Arrange, Act, Assert**

1. **Arrange:** make the objects.
2. **Act:** call one method.
3. **Assert:** check the result.

## **When It Helps**

- Clear rules, calculations, bug fixes (write a test that shows the bug first).
- Less helpful when you are only trying ideas.

More: [[JUnit]], [[Mockito]], [[07 - Designing for Tests]]

**Remember:** Red → Green → Refactor, in small steps.
