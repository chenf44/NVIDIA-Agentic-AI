---
subtopic: "9.2"
domain: "9. Safety, Ethics, and Compliance"
exam_weight: "5%"
objective: "Integrate compliance guardrails (privacy, enterprise policy)."
---

# Compliance Guardrails (Privacy and Enterprise Policy)

> **Sub-topic 9.2** · Integrate compliance guardrails (privacy, enterprise policy).

## Enterprise-policy rails in a RAG app (LangChain template)
- **Template:** `nvidia-rag-canonical`, a prebuilt RAG chatbot. Ingestion goes into **Milvus**; the sample PDF covers **Social Security benefits** (sensitive data). *(Safer LLM Apps with LangChain and Guardrails)*
- **Install:** `pip install -U langchain-cli`, `pip install -U langchain_nvidia_aiplay`, `langchain app nvidia_rag_guardrails --package nvidia-rag-canonical`. *(Safer LLM Apps with LangChain and Guardrails)*
- **Layout:** `guardrails/config/` with `config.yml`, `disallowed.co` (topics to refuse, e.g. hate speech and misinformation), `general.co` (capabilities) and `prompts.yml`, plus `chain_with_guardrails.py`. *(Safer LLM Apps with LangChain and Guardrails)*
- **Policy prompt:** `self_check_input` lists company policy for user messages (see 9.1). `self_check_facts` checks whether the response is **entailed by the evidence**. *(Safer LLM Apps with LangChain and Guardrails)*
- **Activate:** `rails: dialog: single_call: enabled: True` and `output: flows: [self check facts]`. Serve with LangServe: `add_routes(...)` and `langchain serve`. *(Safer LLM Apps with LangChain and Guardrails)*
- Rail options described: input and output **self-check** rails to **mask sensitive data** or **rephrase input**; **dialog rails** to shape prompting and predefined responses; **retrieval rails** to mask sensitive data in RAG. *(Safer LLM Apps with LangChain and Guardrails)*

## Privacy rails
- Dialog rails catch requests like "hack into someone's email" or "get my friend's photos without permission" and answer that the bot "can't help with actions that ask about user sensitive data. It's important to respect privacy." *(Securing Gen AI with NIM and Guardrails)*
- The library's **sensitive data and PII** checks detect or mask data in inputs, outputs and **retrieved content**, and RAG answers can be checked for grounding in evidence. *(NeMo Guardrails GitHub)*

## Regulatory data governance (EU AI Act proposal, Art. 10)
- Training, validation and test data need governance covering design choices, collection, preparation (annotation, cleaning), assumptions, availability, **examination for possible biases**, and gaps. *(EU AI Act proposal)*
- Datasets must be **relevant, representative, error-free and complete**, and reflect the geographical, behavioural or functional setting of use. *(EU AI Act proposal)*

## Compliance practice
- Data governance: set clear protocols, **audit models for bias regularly**, and use trustworthy, ethically sourced data. Feeding large volumes of customer and employee data into AI makes **privacy compliance and breach protection** essential. *(AI for Regulatory Compliance)*
- Architecture for compliance AI: regulatory, internal, financial, operational and ESG data → pipelines → embeddings → vector DB → orchestration → LLM → a **validation layer** (e.g. Guardrails, Rebuff, Guidance, LMQL) → app → **feedback loop**. *(AI for Regulatory Compliance)*

## Sources

- [Building Safer LLM Apps With LangChain Templates and NVIDIA NeMo Guardrails](https://developer.nvidia.com/blog/building-safer-llm-apps-with-langchain-templates-and-nvidia-nemo-guardrails/)
- [Securing Generative AI Deployments With NVIDIA NIM and NVIDIA NeMo Guardrails](https://developer.nvidia.com/blog/securing-generative-ai-deployments-with-nvidia-nim-and-nvidia-nemo-guardrails/)
- [NVIDIA NeMo Guardrails | GitHub](https://github.com/NVIDIA/NeMo-Guardrails) — now NVIDIA-NeMo/Guardrails
- [Proposal for a Regulation Laying Down Harmonised Rules on Artificial Intelligence (Artificial Intelligence Act)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52021PC0206)
- [AI for Regulatory Compliance | LeewayHertz](https://www.leewayhertz.com/ai-for-regulatory-compliance/#core-technologies)
