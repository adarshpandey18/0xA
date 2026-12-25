**Definition:**

- **Code smell:** a sign that the design may have a problem.
- **Refactoring:** changing the structure **without** changing what the code does.

|Smell|Sign|Fix|
|---|---|---|
|**Long method**|Needs scrolling or comments per part|Extract method|
|**God class**|Does everything|Split by responsibility|
|**Long parameter list**|5+ parameters|Parameter object, [[Builder Design Pattern]]|
|**Type `switch` everywhere**|Same `if type ==` in many places|[[Strategy Design Pattern]], [[State Design Pattern]]|
|**Primitive obsession**|`String email`, `long price`|Value object (`Email`, `Money`)|
|**Feature envy**|Method uses another class's data more than its own|Move the method there|
|**Shotgun surgery**|One change → edits in many files|Bring related code together|
|**Duplicate code**|Same logic copied|Extract a common method|
|**Boolean flag parameter**|`save(order, true)`|Two clear methods|
|**Message chain**|`a.getB().getC()`|Law of Demeter|
|**Dead code**|Never used|Delete it; Git keeps history|
|**Too many patterns**|Interface with one class and no reason|Make it simple|

## **Safe Steps**

1. Write tests for current behaviour first.
2. Make one small change.
3. Run the tests.
4. Commit. Repeat.

- Don't mix refactoring and new features in the same commit.

## **Example**

```java
// Before: flag + primitive values + magic number
double price(double amount, boolean member) {
    if (member) return amount * 0.9;
    return amount;
}

// After: names explain the rule, easy to add more
interface PriceRule { Money apply(Money amount); }
class MemberPrice implements PriceRule { ... }
class RegularPrice implements PriceRule { ... }
```

**Remember:** Refactor when you need to change the code, not just because it looks old.
