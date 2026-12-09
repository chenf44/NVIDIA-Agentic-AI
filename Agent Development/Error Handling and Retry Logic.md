---
subtopic: "2.4"
domain: "2. Agent Development"
exam_weight: "15%"
objective: "Implement error handling (retry logic, graceful failure recovery)."
---

# Error Handling and Retry Logic

> **Sub-topic 2.4** · Implement error handling (retry logic, graceful failure recovery).

## Transient faults: what and why
- Brief **loss of connectivity**, a **temporarily unavailable** service, or **timeouts** when a service is busy. They usually clear on their own, so retrying after a delay tends to work. *(Transient Fault Handling)*
- More common in the cloud because of **throttling** of shared resources, **commodity hardware** that gets recycled or replaced, extra **routers and load balancers**, and variable network conditions across the internet. *(Transient Fault Handling)*
- Handling them at the application level **prevents cascading failures** that would otherwise escalate to incident response or disaster recovery. *(Transient Fault Handling)*

## Retry pattern: three responses
1. **Cancel:** the fault isn't transient or won't succeed if repeated.
2. **Retry immediately:** a rare fault, such as a corrupted packet.
3. **Retry after a delay:** connectivity or busy faults, with delays growing incrementally or exponentially. *(Retry Pattern)*

## Deciding whether to retry
- **Use built-in retry** in SDKs and client libraries unless you have well-understood reasons not to. *(Transient Fault Handling)*
- **Retry:** HTTP **429** and **5xx**. **Don't retry:** most 4xx (400, 401, 403, 404) or operations that can't succeed. Services you build should return hints like an `isTransient` value and a suggested delay. *(Transient Fault Handling)*
- Interactive operations: **fail fast** after few retries with short delays and show "please try again later". Batch operations: more retries with exponential delays. *(Retry Pattern)*

## Interval strategies
| Strategy | Example |
|---|---|
| Exponential back-off (+ **jitter**) | 2s, 4s, 8s… |
| Incremental | 3s, 7s, 11s |
| Regular | Every 3s |
| Immediate | **At most once**, then switch strategy |
| Randomization | Combine with any of the above so clients don't retry in sync |
- Use exponential back-off with jitter for background work, and immediate or regular intervals for interactive work. Keep the total (timeout + delays × retries) within the end-to-end latency **SLO**. *(Transient Fault Handling)*
- **Set timeouts on every outbound call before adding retries.** Timeouts that are too long pile up threads; ones that are too short fail calls that would have succeeded. *(Transient Fault Handling)*
- Honour **`Retry-After`**, which takes precedence over client-side back-off. *(Transient Fault Handling)*

## Antipatterns and limits
- **Layered retries multiply:** 3 retries at two layers means 9 attempts against the service. Have the lower layer fail fast and report up. *(Transient Fault Handling, Retry Pattern)*
- Never retry endlessly. Set a **retry budget** across all requests (e.g. **60 retries per minute** per dependency), and fail immediately once it's spent. *(Transient Fault Handling)*
- Avoid regular intervals with many attempts on Azure; prefer exponential back-off with circuit breaking. *(Transient Fault Handling)*
- Send work that exhausts its retries to a **dead-letter queue** so the request isn't lost. *(Transient Fault Handling)*
- **Idempotency:** a request may succeed and the response still be lost, so a retry could double-charge a card. Design steps to be idempotent. *(Retry Pattern, Transient Fault Handling)*
- **Transactions:** tune retries to reduce the need to undo all steps. *(Retry Pattern)*
- Retry isn't a fix for scalability. Frequent busy faults mean the service should **scale out**. *(Retry Pattern)*

## Circuit Breaker
| State | Behaviour |
|---|---|
| **Closed** | Requests pass. A **time-based failure counter** counts recent failures; once a threshold within a time window is passed → Open, starting a timeout timer |
| **Open** | Requests **fail immediately**. When the timer expires → Half-Open |
| **Half-Open** | A **limited number** of trial requests pass. A set number of consecutive successes → Closed (counter reset); **any failure** → Open, timer restarted |
- Half-Open stops a recovering service from being flooded. *(Circuit Breaker Pattern)*
- Variants: increase the open timeout (seconds, then minutes); return a **meaningful default** while Open; **ping a health endpoint** instead of using a timer; journal requests and **replay** them later; adjust thresholds adaptively with ML. *(Circuit Breaker Pattern)*
- Considerations: count exception types differently (e.g. more timeouts needed to trip than hard failures), provide a **manual override**, don't block concurrent callers, use separate breakers per shard or provider, trip immediately on an explicit "try again in N minutes" response, and use distributed tracing. *(Circuit Breaker Pattern)*
- **Retry vs breaker:** retry expects eventual success; the breaker prevents calls likely to fail. To combine them, **retry through the breaker** and stop when it reports a non-transient fault. *(Circuit Breaker Pattern)*

## Logging, testing, fallbacks
- Log transient faults as **warnings**, not errors. *(Transient Fault Handling)* Log early attempts as informational and **only the final failure as an error**. *(Retry Pattern)*
- Alert on rising failure rate, average retries, and time until success. Log whether throttling or connection failure caused each retry. *(Transient Fault Handling)*
- Test with fault injection or chaos engineering (e.g. **Azure Chaos Studio**, also in CI/CD), mock services and high-load tests. Keep retry policy values in **central configuration**. *(Transient Fault Handling)*
- Fallbacks when an operation keeps failing: another region or instance, a simpler compatible service, queue it for later, degrade gracefully, or show an "unavailable" message. *(Transient Fault Handling)*

## In agents
- Structured workflows **re-run a failed agent up to a limit**. Dynamic workflows persist state in memory so tools can be retried without extra logic. The hybrid uses both. *(Design Considerations)*
- Toolkit settings: `parse_agent_response_max_retries: 3` and `retry_parsing_errors: true` for unparseable agent output. *(Agent Toolkit overview, Improve AI Code Generation)*
- For failed API or tool calls, add fallbacks and retries, e.g. switch to a backup LLM provider. *(MS Production Patterns)*

## Sources

- [Transient Fault Handling—Azure Architecture Center | Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/best-practices/transient-faults)
- [Retry Pattern—Azure Architecture Center | Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry)
- [Circuit Breaker Pattern—Azure Architecture Center | Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker)
- [Design Considerations of Advanced Agentic AI for Real-World Applications](https://medium.com/@official.indrajit.kar/design-considerations-of-advanced-agentic-ai-for-real-world-applications-c5ef317ba1e1)
- [NVIDIA Agent Intelligence Toolkit Overview](https://docs.nvidia.com/aiqtoolkit/latest/index.html) — now the NeMo Agent Toolkit docs
- [Improve AI Code Generation Using NVIDIA Agent Intelligence Toolkit](https://developer.nvidia.com/blog/improve-ai-code-generation-using-nvidia-agent-intelligence-toolkit/) — listed under Domains 7 and 10; now titled Improve AI Code Generation Using NVIDIA NeMo Agent Toolkit
- [AI Agents for Beginners—Production Patterns | Microsoft](https://microsoft.github.io/ai-agents-for-beginners/10-ai-agents-production/) — listed under Domain 3
