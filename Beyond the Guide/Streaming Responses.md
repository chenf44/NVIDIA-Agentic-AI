---
type: "beyond-the-guide"
related_subtopics: ["2.5", "10.1"]
---

# Streaming Responses

> **Beyond the guide.** This note is NOT built from the study guide's readings. It fills a gap flagged in the notes below, using the sources listed at the end. Lines marked *(general knowledge)* are common practice with no single source; treat them with more care.

**Fills gaps in:** [2.5 Dynamic Conversation Flows and Streaming](../Agent%20Development/Dynamic%20Conversation%20Flows%20and%20Streaming.md) · [10.1 User-in-the-Loop Interfaces](../Human-AI%20Interaction%20and%20Oversight/User-in-the-Loop%20Interfaces.md)

## Why stream *(general knowledge)*
- Users see the first words in well under a second instead of waiting for the full answer, which cuts **perceived latency** (time to first token).
- Agents can also stream **status events**: "searching documents…", "calling the CRM tool…".

## Server-Sent Events (SSE)
- A **one-way** connection from server to client over ordinary HTTP; the client can't send events back on it. *(MDN)*
- The server responds with the MIME type `text/event-stream`; each message is a block of text ended by a blank line. *(MDN)*
- Fields include `data:`, `event:` (named event types) and `retry:` (how long the client waits before reconnecting). *(High Performance Browser Networking; MDN)*
- A2A uses SSE to stream incremental task updates. *(A2A key concepts)*

## SSE vs WebSockets *(general knowledge)*

| | SSE | WebSockets |
|---|---|---|
| Direction | Server → client | Both ways |
| Protocol | Plain HTTP | Upgraded connection |
| Typical use | Token streaming from an LLM | Voice agents, live collaboration, client interrupts |

## Design tips *(general knowledge)*
- Support **cancel** mid-stream so users can stop a wrong answer.
- **Streaming vs guardrails:** an output check that needs the whole answer conflicts with streaming. Options: check in small chunks, or hold back only the risky parts.
- Send a final event with usage, citations and any error, so the UI knows the stream ended cleanly.

## Sources

- [Using server-sent events (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)
- [Server-Sent Events (High Performance Browser Networking)](https://hpbn.co/server-sent-events-sse/)
- [A2A Protocol: Key Concepts](https://a2a-protocol.org/latest/topics/key-concepts/)
