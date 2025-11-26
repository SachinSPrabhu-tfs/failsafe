# Failsafe Resilience Podcast: Two-Engineer Chat

**Speaker A (Host):** Welcome back to "Resilient Systems Radio". Today we're exploring the Failsafe Java library—a toolkit for retries, circuit breakers, timeouts, bulkheads, and rate limiters. Let's unpack how it keeps code steady under pressure.

**Speaker B (Co-host):** Great topic! Failsafe centers on policies that you compose around your code. The entry point is `Failsafe.with(...)`, which wraps executions with layers like fallback, retry, and circuit breaking so each policy evaluates results in reverse order of composition. That’s how you get a processing chain such as `Fallback(RetryPolicy(CircuitBreaker(Supplier)))` without any boilerplate. 【F:core/src/main/java/dev/failsafe/Failsafe.java†L25-L85】

---

## Segment 1: Retries and Defensive Defaults

**Speaker A:** The retry story starts with `RetryPolicy`. Out-of-the-box, the builder gives you three attempts with no delay, and you can override that with backoff strategies or jitter. The `ofDefaults` factory wraps that sensible baseline. 【F:core/src/main/java/dev/failsafe/RetryPolicy.java†L18-L55】

**Speaker B:** And because `RetryPolicy` implements `Policy`, you can stack it with others. It keeps the configuration in `RetryPolicyConfig`, so the builder pattern is consistent across the library. 【F:core/src/main/java/dev/failsafe/RetryPolicy.java†L18-L61】

---

## Segment 2: Circuit Breakers—Fast Failure

**Speaker A:** Circuit breakers prevent cascading failures. Failsafe models the classic CLOSED → OPEN → HALF_OPEN cycle, opening after configurable failure thresholds and half-opening after a delay to probe recovery. 【F:core/src/main/java/dev/failsafe/CircuitBreaker.java†L20-L169】

**Speaker B:** The default builder opens after one failure, waits a minute, then closes after one success—handy for quick demos. The API exposes permit acquisition so you can proactively fail fast when the breaker is OPEN. 【F:core/src/main/java/dev/failsafe/CircuitBreaker.java†L57-L134】

---

## Segment 3: Timeouts—Never Hang Forever

**Speaker A:** Timeouts cancel executions that run too long, throwing `TimeoutExceededException`. They can even interrupt threads or cancel async futures, and they run checks on a scheduler or the common pool. 【F:core/src/main/java/dev/failsafe/Timeout.java†L25-L86】

**Speaker B:** Configuration is via `Timeout.builder(Duration)`, and there’s a shorthand `Timeout.of(duration)` if you just need the core safeguard. 【F:core/src/main/java/dev/failsafe/Timeout.java†L50-L86】

---

## Segment 4: Bulkheads—Limit Concurrency

**Speaker A:** Bulkheads cap concurrent executions to shield downstream systems. The builder starts with a max concurrency and zero wait by default, and you can set a max wait time to block before rejecting work. 【F:core/src/main/java/dev/failsafe/Bulkhead.java†L22-L117】

**Speaker B:** There are blocking and non-blocking permit methods, and exceeding capacity raises `BulkheadFullException`. That lets you backpressure callers instead of overloading shared resources. 【F:core/src/main/java/dev/failsafe/Bulkhead.java†L70-L117】

---

## Segment 5: Rate Limiting—Smooth or Bursty

**Speaker A:** Rate limiters regulate throughput using permits, with smooth or bursty modes. Smooth spreads requests evenly; bursty allows short spikes up to a cap per period. 【F:core/src/main/java/dev/failsafe/RateLimiter.java†L20-L121】

**Speaker B:** Builders cover smooth or bursty configurations and let you choose blocking `acquire` or non-blocking `tryAcquire`/`reserve` flows. Failures can throw `RateLimitExceededException` or return booleans, so you choose the control style. 【F:core/src/main/java/dev/failsafe/RateLimiter.java†L20-L158】

---

## Segment 6: Putting It Together

**Speaker A:** The magic is composition. You might wrap a database call with `Timeout.of(...)`, then a `RetryPolicy` with backoff, and finally a `CircuitBreaker` to avoid hammering an unhealthy service. Failsafe evaluates each policy in reverse order, so the breaker guards first, retries come next, and fallback logic wraps everything. 【F:core/src/main/java/dev/failsafe/Failsafe.java†L25-L85】

**Speaker B:** That’s a wrap! Failsafe turns resilience patterns into reusable policies you can mix and match without wiring complexity, giving you predictable behavior under failure.
