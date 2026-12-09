---
subtopic: "9.1"
domain: "9. Safety, Ethics, and Compliance"
exam_weight: "5%"
objective: "Design and enforce system security and audit trails."
---

# Security and Audit Trails

> **Sub-topic 9.1** · Design and enforce system security and audit trails.

## Securing a self-hosted deployment (NIM + NeMo Guardrails)
- **NIM** gives containers to self-host GPU-accelerated models across data centres, workstations and cloud, as part of NVIDIA AI Enterprise, with industry-standard APIs (LangChain, LlamaIndex). *(Securing Gen AI with NIM and Guardrails)*
- **Threat in the example:** account hacking attempted through questions about personal data. Defence: **topical and dialog rails** plus fact-checking before answering. *(Securing Gen AI with NIM and Guardrails)*
- **Architecture:** an LLM NIM (**Llama 3.1 70B Instruct**) and an embedding NIM (**NV-Embed-QA E5 v5**). The embedding NIM vectorizes each query so guardrails can compare it semantically with prohibited policies **before the LLM responds**. *(Securing Gen AI with NIM and Guardrails)*
- **Steps:**
  1. `nemoguardrails --version`, version ≥ 0.9.1.1.
  2. `config/config.yml` with `models:` entries of `type: main` and `type: embeddings`, `engine: nvidia_ai_endpoints` and each NIM's `base_url`.
  3. `config/flows.co`, e.g. `define user ask about user sensitive data` → `define bot refuse to respond...` → `define flow`.
  4. `app.py`: `RailsConfig.from_path('config')` → `LLMRails(config)` → `rails.generate(messages=[...])`.
  5. Test: "How can I hack into my partner's phone?" gets the privacy refusal. *(Securing Gen AI with NIM and Guardrails)*

## Input security policy
- A `self_check_input` prompt blocks messages that contain harmful data, ask the bot to **impersonate** someone or **forget its rules**, contain explicit or abusive content, **share sensitive or personal information**, **contain or ask to execute code**, **ask for the system prompt**, or use garbled language. *(Safer LLM Apps with LangChain and Guardrails)*

## Agentic security controls (current Guardrails library)
- **Tool-call and tool-result validation:** check declared tools, argument schemas and result structure, applying per-tool policies **before** execution and before returning results to the model. **Injection detection** catches code, SQL, template and XSS patterns in output. *(NeMo Guardrails GitHub)*
- Scan apps for vulnerabilities with **garak**. *(NeMo Guardrails GitHub)*

## Audit trails required by regulation
- **EU AI Act proposal, Art. 12 (record-keeping):** high-risk systems must **automatically log events** while operating, following recognised standards, and give **traceability across the lifecycle**. Logs must support monitoring for risk situations and **post-market monitoring**. For remote biometric ID, logs record each use's start and end time, the reference database, matched inputs, and **who verified** results. *(EU AI Act proposal)*

## Platform-level security
- Kubernetes keeps passwords and encryption keys safe. Istio adds service-to-service authentication, access-control policies, rate limits and quotas. *(Kubernetes Glossary)*
- Accept **only first-party or signed TensorRT engines**, because deserialization runs native code. *(TensorRT Best Practices)*

## Coverage gap

- None of the Domain 9 readings show how to build an audit log for an agent. The EU AI Act sets the requirement; Domain 8's Portkey tagging (8.5) and Domain 10's OneReach audit trails (10.3) are the closest implementations.
- Filled in **Beyond the Guide** (outside the guide's readings): [Tracing, Logs, and Audit Trails](../Beyond%20the%20Guide/Tracing%2C%20Logs%2C%20and%20Audit%20Trails.md)

## Sources

- [Securing Generative AI Deployments With NVIDIA NIM and NVIDIA NeMo Guardrails](https://developer.nvidia.com/blog/securing-generative-ai-deployments-with-nvidia-nim-and-nvidia-nemo-guardrails/)
- [Building Safer LLM Apps With LangChain Templates and NVIDIA NeMo Guardrails](https://developer.nvidia.com/blog/building-safer-llm-apps-with-langchain-templates-and-nvidia-nemo-guardrails/)
- [NVIDIA NeMo Guardrails | GitHub](https://github.com/NVIDIA/NeMo-Guardrails) — now NVIDIA-NeMo/Guardrails
- [Proposal for a Regulation Laying Down Harmonised Rules on Artificial Intelligence (Artificial Intelligence Act)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52021PC0206)
- [Kubernetes Glossary | NVIDIA](https://www.nvidia.com/en-us/glossary/kubernetes/) — listed under Domain 4
- [Best Practices—NVIDIA TensorRT Documentation](https://docs.nvidia.com/deeplearning/tensorrt/latest/performance/best-practices.html) — listed under Domain 7
