**Definition:** Adapter is a structural pattern that makes two classes with **different interfaces** work together. Like a travel plug.

## **Problem**

Your code calls `PaymentGateway.pay(rupees)`. A vendor library has `makePayment(paise, currency)`. You cannot change the library.

## **Solution**

```mermaid
classDiagram
    class PaymentGateway {
        <<interface>>
        +pay(long rupees) boolean
    }
    class VendorAdapter {
        -VendorSdk sdk
        +pay(long rupees) boolean
    }
    class VendorSdk {
        +makePayment(long paise, String currency) String
    }
    PaymentGateway <|.. VendorAdapter
    VendorAdapter --> VendorSdk : translates
    CheckoutService --> PaymentGateway
```

## **Implementation**

```java
// What our app expects
interface PaymentGateway { boolean pay(long rupees); }

// Outside library: cannot be changed
class VendorSdk {
    String makePayment(long paise, String currency) {
        System.out.println("Vendor got " + paise + " paise in " + currency);
        return "OK";
    }
}

// Translates our call into the vendor's call
class VendorAdapter implements PaymentGateway {
    private final VendorSdk sdk;
    VendorAdapter(VendorSdk sdk) { this.sdk = sdk; }

    public boolean pay(long rupees) {
        String result = sdk.makePayment(rupees * 100, "INR");
        return "OK".equals(result);
    }
}

public class Main {
    public static void main(String[] args) {
        PaymentGateway gateway = new VendorAdapter(new VendorSdk());
        System.out.println("Paid: " + gateway.pay(250));
    }
}
```

**Output**

```text
Vendor got 25000 paise in INR
Paid: true
```

## **What an Adapter Should Translate**

- Method names and parameters
- Units (rupees ↔ paise, kg ↔ lb)
- Error codes → your own exceptions
- Vendor data classes → your own classes

Vendor classes should not leak into your business code.

## **Real-World Examples**

- `InputStreamReader`: turns a byte stream into a character reader
- Carrier, payment and SMS vendor integrations. See [[15 - Multi-Carrier Shipping LLD]].

**Remember:** Adapter changes the *shape* of an interface, not the *job*.
