# Virtusa – Technical Interview Questions & Answers

**Role:** MERN Stack Developer (Wealth Management)  
**Round:** First technical interview | **Date:** 12 December 2026 | **Platform:** VeriKlick

## 1. How does Node.js handle concurrency and database requests?

### ✅ Key concepts

- **Call stack:** Executes JavaScript on the main thread.
- **Event loop:** Schedules callbacks when asynchronous work completes.
- **Non-blocking I/O:** Allows other requests to proceed while waiting for the database.
- **Async/await:** Pauses the async function, not the main thread.

### 🎤 Interview answer

> Node.js executes JavaScript on a single main thread but handles concurrent I/O through asynchronous operations and the event loop. While a SQL query is running, Node.js can process other requests. When the result arrives, the async function resumes.

### ❌ Avoid

- Saying Node.js processes only one request at a time.
- Blocking the event loop with CPU-heavy tasks; use worker threads where appropriate.

### 🧠 Memory rule

`Event loop → schedule | async/await → pause function | non-blocking I/O → handle other requests`

---

## 2. Implement a POST /orders endpoint in Express.js

### ✅ Requirements

- `userId`: Non-empty string or positive integer.
- `items`: Non-empty array.
- Call async `saveOrderToDB(userId, items)`.
- Return `400`, `201` or `500` as appropriate.

### ✅ Implementation

```javascript
const express = require('express');
const { randomUUID } = require('node:crypto');
const app = express();

app.use(express.json({ limit: '100kb' }));

async function saveOrderToDB(userId, items) {
  // Mock database operation; replace with real persistence.
  return { orderId: randomUUID(), userId, items };
}

app.post('/orders', async (req, res) => {
  const { userId, items } = req.body ?? {};

  const validUserId =
    (typeof userId === 'string' && userId.trim().length > 0) ||
    (Number.isInteger(userId) && userId > 0);

  if (!validUserId || !Array.isArray(items) || items.length === 0) {
    return res.status(400).json({
      success: false,
      message: 'Valid userId and non-empty items array are required.'
    });
  }

  try {
    const order = await saveOrderToDB(userId, items);
    return res.status(201).json({ success: true, data: order });
  } catch (error) {
    console.error('Order creation failed:', error);
    return res.status(500).json({
      success: false,
      message: 'Unable to create order.'
    });
  }
});

app.listen(3000, () => console.log('Server running on port 3000'));
```

### 🎤 Interview answer

> I validate the request before calling the database, await the asynchronous save operation, return 201 on success, and catch database errors to return 500 without exposing internal details.

| Status | Meaning |
|---|---|
| 400 | Invalid input |
| 201 | Order created |
| 500 | Unexpected server error |

### 🧠 Memory rule

`Validate → Save → Respond → Catch errors`

**Production:** Authentication, item-level validation, parameterized queries and idempotency.

---

## 3. Write a stored procedure to return the top 10 customers by total order amount

### ✅ Requirements

Accept `@StartDate` and `@EndDate`, join Orders and Customers by CustomerId, filter by date, and return the top 10 customers by total amount.

### ✅ Implementation

```sql
CREATE PROCEDURE dbo.usp_GetTopCustomerOrders
    @StartDate DATE,
    @EndDate DATE
AS
BEGIN
    SET NOCOUNT ON;

    IF @StartDate IS NULL OR @EndDate IS NULL
       OR @StartDate > @EndDate
    BEGIN
        THROW 50001, 'Invalid date range.', 1;
    END;

    SELECT TOP (10)
        c.CustomerId,
        c.CustomerName,
        SUM(o.Amount) AS TotalOrderAmount
    FROM dbo.Orders AS o
    INNER JOIN dbo.Customers AS c
        ON o.CustomerId = c.CustomerId
    WHERE o.OrderDate >= @StartDate
      AND o.OrderDate < DATEADD(DAY, 1, @EndDate)
    GROUP BY c.CustomerId, c.CustomerName
    ORDER BY TotalOrderAmount DESC, c.CustomerId ASC;
END;
```

```sql
EXEC dbo.usp_GetTopCustomerOrders
    @StartDate = '2026-01-01',
    @EndDate = '2026-01-31';
```

### 🎤 Interview answer

> I validate the date range, join the tables by CustomerId, filter orders by date, group by customer, calculate SUM(Amount), and return the top 10 in descending order.

### ❌ Avoid

- Using `LIMIT 10` in SQL Server; use `TOP (10)`.
- Excluding orders later on the end date when OrderDate contains a time.

**Optimization:** Consider an index on `Orders(OrderDate, CustomerId) INCLUDE (Amount)` and verify the execution plan.

### 🧠 Memory rule

`Validate → JOIN → WHERE → GROUP BY + SUM → ORDER BY DESC → TOP 10`

---

## 4. How do you prevent cascading failures in microservices?

**Scenario:** Slow database responses cause request queues to grow and affect downstream services.

### ✅ Resilience patterns

| Pattern | Purpose |
|---|---|
| Timeout | Stop waiting for slow dependencies. |
| Circuit breaker | Fail fast when a dependency repeatedly fails. |
| Bulkhead | Isolate resource pools and failures. |
| Backpressure | Bound queues and reject excess work. |
| Rate limiting | Control incoming traffic. |
| Retry with backoff and jitter | Retry transient failures without flooding services. |
| Message queue | Decouple suitable asynchronous workloads. |
| Graceful degradation | Keep essential functionality available. |

### 🎤 Interview answer

> I would use timeouts and circuit breakers to fail fast, bulkheads to isolate resources, and backpressure to prevent queue overflow. I would retry only safe or idempotent operations with bounded exponential backoff and jitter, and monitor latency, errors and connection pool usage.

### ❌ Avoid

- Unlimited retries or queues.
- Retrying non-idempotent operations blindly.

### 🧠 Memory rule

`Timeout → stop waiting | Circuit breaker → fail fast | Bulkhead → isolate | Backpressure → limit work`

---

*Four questions taken from the interview screenshots. Answers are study suggestions, not verbatim submissions. AI/LLM questions were not visible. Code is not runtime-tested. The database mock does not persist orders; use a rejecting mock to test the 500 response. SQL date handling assumes EndDate is below the maximum SQL Server date.*
