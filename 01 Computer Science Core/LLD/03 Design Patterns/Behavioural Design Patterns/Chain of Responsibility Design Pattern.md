**Definition:** Chain of Responsibility is a behavioural pattern that passes a request through a **line of handlers**. Each handler acts, stops the request, or passes it on.

```mermaid
flowchart LR
    R["Request"] --> A["AuthHandler"] --> B["RateLimitHandler"] --> C["ValidationHandler"] --> S["Service"]
    A -. "stop" .-> X["Reject"]
    B -. "stop" .-> X
    C -. "stop" .-> X
```

## **Implementation**

```java
import java.util.*;

record Request(String user, String body) {}

abstract class Handler {
    private Handler next;

    static Handler chain(Handler first, Handler... rest) {
        Handler current = first;
        for (Handler h : rest) { current.next = h; current = h; }
        return first;
    }

    final String handle(Request r) {
        Optional<String> error = check(r);
        if (error.isPresent()) return "Rejected: " + error.get();
        return next == null ? "Accepted" : next.handle(r);
    }
    protected abstract Optional<String> check(Request r);
}

class AuthHandler extends Handler {
    protected Optional<String> check(Request r) {
        return r.user() == null ? Optional.of("not logged in") : Optional.empty();
    }
}

class RateLimitHandler extends Handler {
    private final Map<String, Integer> count = new HashMap<>();
    protected Optional<String> check(Request r) {
        return count.merge(r.user(), 1, Integer::sum) > 2 ? Optional.of("too many requests") : Optional.empty();
    }
}

class ValidationHandler extends Handler {
    protected Optional<String> check(Request r) {
        return r.body().isBlank() ? Optional.of("empty body") : Optional.empty();
    }
}

public class Main {
    public static void main(String[] args) {
        Handler chain = Handler.chain(new AuthHandler(), new RateLimitHandler(), new ValidationHandler());
        System.out.println(chain.handle(new Request(null, "hi")));
        System.out.println(chain.handle(new Request("asha", "hi")));
        System.out.println(chain.handle(new Request("asha", " ")));
        System.out.println(chain.handle(new Request("asha", "hi")));
    }
}
```

**Output**

```text
Rejected: not logged in
Accepted
Rejected: empty body
Rejected: too many requests
```

## **Two Styles**

- **Everyone gets a turn:** filters, middleware (used above).
- **First one that can handle it, stops it:** support levels, approval by amount.

## **Real-World Examples**

- Servlet filters and the Spring Security filter chain
- Approval flow: team lead → manager → director

**Remember:** Many checks in a line, easy to add, remove or reorder.
