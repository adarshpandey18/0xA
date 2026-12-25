**Definition:** Good error handling finds bad input early, gives a clear message, and keeps data correct.

## **Three Kinds of Errors**

|Kind|Example|What to do|HTTP|
|---|---|---|---|
|Bad input|Quantity = -1|Reject at the start|400|
|Business rule|Seat already booked|Own exception type|409 or 422|
|System failure|Database down, vendor timeout|Log, retry if safe, hide details|500, 502, 503|

## **Where to Check**

- **Controller:** format, required fields (`@Valid`).
- **Domain:** business rules, always. Other callers may skip the controller.
- **Database:** last guard (`NOT NULL`, `UNIQUE`).

## **Rules**

- Never leave a `catch` block empty.
- Catch only where you can do something useful.
- Keep the original cause: `new PaymentException("Charge failed", e)`.
- Log an error **once**, not at each layer.
- Don't use exceptions for normal flow. "Not found" can be `Optional`.
- Don't show stack traces or SQL to users.

## **Example: Spring Boot**

```java
class SeatTakenException extends RuntimeException {
    SeatTakenException(String seat) { super("Seat " + seat + " is already booked"); }
}

@RestControllerAdvice
class ApiErrorHandler {
    @ExceptionHandler(SeatTakenException.class)
    ProblemDetail seatTaken(SeatTakenException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, e.getMessage());
    }
}
```

`ProblemDetail` needs Spring 6 / Spring Boot 3 or newer.

## **Checked vs Unchecked**

- **Checked** (`IOException`): the compiler forces the caller to handle it.
- **Unchecked** (`RuntimeException`): no force. Spring apps mostly use this.
- **Trap:** by default, `@Transactional` rolls back for unchecked exceptions, not for checked ones.

**Remember:** Fail early, fail clearly, never hide an error.
