---
type: "beyond-the-guide"
related_subtopics: ["8.2", "9.1", "10.3"]
---

# Tracing, Logs, and Audit Trails

> **Beyond the guide.** This note is NOT built from the study guide's readings. It fills a gap flagged in the notes below, using the sources listed at the end. Lines marked *(general knowledge)* are common practice with no single source; treat them with more care.

**Fills gaps in:** [8.2 Logs, Errors, and Root Cause Diagnosis](../Run%2C%20Monitor%2C%20and%20Maintain/Logs%2C%20Errors%2C%20and%20Root%20Cause%20Diagnosis.md) · [9.1 Security and Audit Trails](../Safety%2C%20Ethics%2C%20and%20Compliance/Security%20and%20Audit%20Trails.md) · [10.3 Transparency and Decision Traceability](../Human-AI%20Interaction%20and%20Oversight/Transparency%20and%20Decision%20Traceability.md)

## Distributed tracing (OpenTelemetry)
- A **span** is one unit of work; spans that share a `trace_id` form a **trace**, and `parent_id` gives the hierarchy. The root span has no parent. *(OpenTelemetry traces)*
- A trace is like a set of structured logs with context, correlation and hierarchy built in — even across processes and machines. *(OpenTelemetry traces)*
- A span's context (TraceId, SpanId, TraceFlags) is what gets **propagated** between services, e.g. through W3C Trace Context headers. *(OpenTelemetry trace data model)*
- OpenTelemetry has GenAI semantic conventions covering model spans, agent spans, events, metrics and MCP; they now live in a separate repository. *(OpenTelemetry GenAI semconv)*

**For agents** *(general knowledge)*: one trace per user request; child spans for each LLM call, retrieval, tool call and guardrail check, tagged with model, tokens, latency and errors. Root-cause diagnosis then means finding the failing or slowest span.

## Audit trails
- An audit log is a chronological record that lets you **reconstruct** who did what, in order. *(OWASP Logging Cheat Sheet)*
- Always log authentication successes and failures and authorization failures. *(OWASP Logging Cheat Sheet)*
- Never log raw passwords, access tokens or session IDs (use a hash if you need correlation). Detect tampering, move logs to read-only storage, and restrict and monitor access to the logs. *(OWASP Logging Cheat Sheet, as summarised by Safeguard)*
- Keep audit trails separate from ordinary process-monitoring logs. *(OWASP Logging Cheat Sheet)*

**For agents** *(general knowledge)*: record the user, the agent and version, each tool called with its arguments, any human approval, and the outcome.

## Exam angle
- "Find which step of a multi-agent request was slow or failed" → distributed tracing.
- "Prove later who approved an action" → tamper-evident audit trail.

## Sources

- [Traces (OpenTelemetry concepts)](https://opentelemetry.io/docs/concepts/signals/traces/)
- [Traces Data Model (OpenTelemetry spec)](https://opentelemetry.io/docs/specs/otel/trace/data-model/)
- [Semantic conventions for generative AI (OpenTelemetry)](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [Logging Cheat Sheet (OWASP)](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [What to log in a web app, and what never to log (Safeguard)](https://safeguard.sh/resources/blog/what-to-log-in-a-web-app-and-what-never-to-log)
