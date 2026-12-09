---
subtopic: "9.4"
domain: "9. Safety, Ethics, and Compliance"
exam_weight: "5%"
objective: "Deploy layered safety frameworks (filters, escalation protocols)."
---

# Layered Safety Frameworks

> **Sub-topic 9.4** · Deploy layered safety frameworks (filters, escalation protocols).

## Layers along the request path
1. **Input moderation (jailbreak rail):** checks the user message before the dialogue system.
2. **Dialog / topical rails:** Colang flows deflect disallowed topics (e.g. "bot inform cannot answer").
3. **Execution rails:** custom actions check LLM input and output, e.g. fact-checking against evidence and hallucination via self-consistency.
4. **Output moderation:** checks the response before it's returned. "Only after passing both moderation rails" does the user get it.
*(arXiv:2310.10501)*
- Programmable rails **complement** alignment-embedded rails. They work across LLM providers and are interpretable. *(arXiv:2310.10501)*

## Layers in practice
- RAG example: **input** self-check policy → **dialog** refusals (misinformation) → **output** `self check facts`. *(Safer LLM Apps with LangChain and Guardrails)*
- NIM example: **dialog rails** (scripted greeting, privacy refusals) plus **semantic matching** via the embedding NIM against prohibited policies, blocking the LLM before it answers. *(Securing Gen AI with NIM and Guardrails)*
- Current library: combine **local regex and CEL rules**, safety models and third-party checks. Check **tool calls before execution** and **tool results after**. Blocked content returns a refusal or an error depending on configuration. Choose output streaming that delivers first then checks, or checks every chunk first. *(NeMo Guardrails GitHub)*

## Escalation and human override (EU AI Act proposal, Art. 14)
- High-risk systems need **human-machine interface tools** so people can oversee them while in use.
- Overseers must be able to understand capabilities and limits and **detect anomalies**, stay aware of **automation bias**, interpret outputs, **disregard, override or reverse** the output, and **interrupt the system with a "stop" button**.
- For remote biometric identification, no action may be taken unless **verified by at least two people**.
*(EU AI Act proposal)*

## Coverage gap

- None of the Domain 9 readings describe escalation workflows (routing to human reviewers, severity tiers). Domain 10's OneReach article (10.4) covers tiered oversight and escalation paths.
- Filled in **Beyond the Guide** (outside the guide's readings): [Escalation and Human Oversight in Practice](../Beyond%20the%20Guide/Escalation%20and%20Human%20Oversight%20in%20Practice.md)

## Sources

- [Large Language Models Are in Context Learners | arXiv:2310.10501](https://arxiv.org/abs/2310.10501) — listed under Domain 5; link resolves to the paper “NeMo Guardrails: A Toolkit for Controllable and Safe LLM Applications with Programmable Rails”
- [Building Safer LLM Apps With LangChain Templates and NVIDIA NeMo Guardrails](https://developer.nvidia.com/blog/building-safer-llm-apps-with-langchain-templates-and-nvidia-nemo-guardrails/)
- [Securing Generative AI Deployments With NVIDIA NIM and NVIDIA NeMo Guardrails](https://developer.nvidia.com/blog/securing-generative-ai-deployments-with-nvidia-nim-and-nvidia-nemo-guardrails/)
- [NVIDIA NeMo Guardrails | GitHub](https://github.com/NVIDIA/NeMo-Guardrails) — now NVIDIA-NeMo/Guardrails
- [Proposal for a Regulation Laying Down Harmonised Rules on Artificial Intelligence (Artificial Intelligence Act)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52021PC0206)
