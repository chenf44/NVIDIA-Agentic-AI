---
subtopic: "9.3"
domain: "9. Safety, Ethics, and Compliance"
exam_weight: "5%"
objective: "Mitigate bias and toxicity in outputs."
---

# Bias and Toxicity Mitigation

> **Sub-topic 9.3** · Mitigate bias and toxicity in outputs.

## Where bias comes from
- AI reflects its creators: algorithms built by people with latent biases can carry them. **Historical data** spreads bias if not checked; Amazon's recruiting AI preferred male CVs after a decade of male-dominated hiring data. Biased AI harms compliance standing, reputation and profit. *(AI for Regulatory Compliance)*
- **Mitigation practice:** clear data governance, **regular bias audits of models**, and trustworthy, ethically sourced data. *(AI for Regulatory Compliance)*

## Regulatory requirements on bias (EU AI Act proposal)
- Data governance must include **"examination in view of possible biases"** and identification of data gaps. Datasets must have appropriate statistical properties for the **persons or groups** the system affects. *(EU AI Act proposal)*
- Providers may process special categories of personal data **only as strictly necessary for bias monitoring, detection and correction**, with safeguards such as pseudonymisation or encryption. *(EU AI Act proposal)*
- Human overseers must stay aware of **automation bias** (over-relying on the system's output). *(EU AI Act proposal)*

## Toxicity filtering with rails
- **Input self-check** blocks harmful, explicit or abusive messages. **Dialog rails** refuse topics like misinformation and hate speech. *(Safer LLM Apps with LangChain and Guardrails)*
- **Output moderation** has a well-aligned LLM check that a response is legal, ethical and not harmful before it's returned. Input moderation catches malicious messages first. *(arXiv:2310.10501)*
- The current library's **content safety** checks inputs and outputs against safety policies, using NVIDIA safety models (Nemotron 3.5 Content Safety, Nemotron Content Safety Reasoning 4B, Llama 3.1 Nemotron Safety Guard 8B V3) or third-party services. *(NeMo Guardrails GitHub)*

## Measuring safe behaviour
- **Topic Adherence (Ragas):** measures whether the agent stays within `reference_topics`. **Precision** = answered on-topic ÷ (answered on-topic + answered off-topic). **Recall** = answered on-topic ÷ (answered on-topic + **wrongly refused**). In the example, a science bot answering a cake-recipe request scored precision 0.67. *(Ragas Agentic Metrics)*
- IEEE **CertifAIEd** includes ontological specifications for ethical **algorithmic bias**, transparency, accountability and privacy. *(IEEE)*

## Sources

- [AI for Regulatory Compliance | LeewayHertz](https://www.leewayhertz.com/ai-for-regulatory-compliance/#core-technologies)
- [Proposal for a Regulation Laying Down Harmonised Rules on Artificial Intelligence (Artificial Intelligence Act)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52021PC0206)
- [Building Safer LLM Apps With LangChain Templates and NVIDIA NeMo Guardrails](https://developer.nvidia.com/blog/building-safer-llm-apps-with-langchain-templates-and-nvidia-nemo-guardrails/)
- [Large Language Models Are in Context Learners | arXiv:2310.10501](https://arxiv.org/abs/2310.10501) — listed under Domain 5; link resolves to the paper “NeMo Guardrails: A Toolkit for Controllable and Safe LLM Applications with Programmable Rails”
- [NVIDIA NeMo Guardrails | GitHub](https://github.com/NVIDIA/NeMo-Guardrails) — now NVIDIA-NeMo/Guardrails
- [Metrics for Agentic AI | Ragas](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/agents/)
- [Ethically Aligned Design | IEEE](https://ethicsinaction.ieee.org/) — redirects to IEEE SA Autonomous and Intelligent Systems initiative page
