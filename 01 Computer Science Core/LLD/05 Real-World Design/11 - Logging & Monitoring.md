**Definition:** Logs tell *what happened*. Metrics tell *how much and how often*. Traces show *where time was spent* across services.

## **Log Levels**

|Level|Use for|
|---|---|
|ERROR|Something failed and needs a person to look|
|WARN|Strange, but the app continues (retry worked)|
|INFO|Important business steps (order placed)|
|DEBUG|Details for finding bugs; usually off in production|

## **Good Logging**

```java
// Bad: no context, and the error details are lost
log.error("Error: " + e.getMessage());

// Good: ids + full exception as the last argument
log.error("Label creation failed orderId={} carrier={}", orderId, carrier, e);
```

- Use `{}` and not `+`. The text is built only if the level is on.
- Add a **correlation id** to every log of one request. In Java, `MDC` does this. Remove it when the request ends.
- **Structured logs** (JSON) are easy to search.
- **Never log** passwords, tokens, card numbers or full personal data.

## **What to Measure**

- **Request rate:** how many calls
- **Errors:** how many fail
- **Duration:** how slow; look at p95/p99, not only the average (p95 = 95% of calls are faster than this)
- **Limits:** thread pool, queue size, database connections

In Spring Boot: Actuator + Micrometer. See [[4.6 Spring Boot Actuator]].

**Remember:** When something breaks at night, logs and metrics are all you have. Plan them in the design.
