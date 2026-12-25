**Definition:** Abstract Factory is a creational pattern that creates **families of related objects** without naming their real classes.

## **Problem**

An app works in India and the US. Each country needs a payment gateway **and** a tax rule that match. Mixing India payment with US tax is a bug.

## **Solution**

One factory per family. Each factory makes all matching objects.

```mermaid
classDiagram
    class RegionFactory {
        <<interface>>
        +paymentGateway() PaymentGateway
        +taxRule() TaxRule
    }
    class PaymentGateway {
        <<interface>>
    }
    class TaxRule {
        <<interface>>
    }
    RegionFactory <|.. IndiaFactory
    RegionFactory <|.. UsFactory
    IndiaFactory ..> UpiGateway : creates
    IndiaFactory ..> GstRule : creates
    UsFactory ..> CardGateway : creates
    UsFactory ..> SalesTaxRule : creates
    PaymentGateway <|.. UpiGateway
    PaymentGateway <|.. CardGateway
    TaxRule <|.. GstRule
    TaxRule <|.. SalesTaxRule
```

## **Implementation**

Tax rates below are only sample numbers.

```java
interface PaymentGateway { String pay(long amount); }
interface TaxRule { long tax(long amount); }

class UpiGateway implements PaymentGateway { public String pay(long a) { return "UPI " + a; } }
class CardGateway implements PaymentGateway { public String pay(long a) { return "Card " + a; } }
class GstRule implements TaxRule { public long tax(long a) { return a * 18 / 100; } }
class SalesTaxRule implements TaxRule { public long tax(long a) { return a * 7 / 100; } }

interface RegionFactory {
    PaymentGateway paymentGateway();
    TaxRule taxRule();
}

class IndiaFactory implements RegionFactory {
    public PaymentGateway paymentGateway() { return new UpiGateway(); }
    public TaxRule taxRule() { return new GstRule(); }
}

class UsFactory implements RegionFactory {
    public PaymentGateway paymentGateway() { return new CardGateway(); }
    public TaxRule taxRule() { return new SalesTaxRule(); }
}

class Checkout {
    private final PaymentGateway gateway;
    private final TaxRule taxRule;

    Checkout(RegionFactory factory) { // gets a matching set
        this.gateway = factory.paymentGateway();
        this.taxRule = factory.taxRule();
    }
    String buy(long amount) { return gateway.pay(amount + taxRule.tax(amount)); }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(new Checkout(new IndiaFactory()).buy(1000));
        System.out.println(new Checkout(new UsFactory()).buy(1000));
    }
}
```

**Output**

```text
UPI 1180
Card 1070
```

## **Trade-off**

- **Easy:** add a new family (new country) → one new factory.
- **Hard:** add a new product (for example, invoice) → every factory must change.

## **Real-World Examples**

- `DocumentBuilderFactory` in Java XML
- UI kits: Windows button + Windows checkbox, Mac button + Mac checkbox

**Remember:** Factory Method makes one product. Abstract Factory makes a matching set.
