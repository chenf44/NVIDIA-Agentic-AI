---
subtopic: "9.5"
domain: "9. Safety, Ethics, and Compliance"
exam_weight: "5%"
objective: "Ensure compliance with licensing and regulatory standards."
---

# Licensing and Regulatory Compliance

> **Sub-topic 9.5** · Ensure compliance with licensing and regulatory standards.

## EU AI Act (2021 Commission proposal)
- A **risk-based approach** with three levels: **unacceptable**, **high**, and **low or minimal**, plus transparency obligations for certain systems. *(EU AI Act proposal)*
| Category | Treatment |
|---|---|
| **Prohibited (Title II)** | Subliminal manipulation; exploiting vulnerable groups (children, people with disabilities) to cause harm; **social scoring by public authorities**; real-time remote biometric ID in public spaces for law enforcement (limited exceptions) |
| **High-risk (Title III)** | Allowed with **mandatory requirements and ex-ante conformity assessment**. Covers safety components of regulated products and stand-alone systems listed in **Annex III**. Classified by **intended purpose** |
| **Transparency (Title IV)** | Systems that interact with humans, detect emotions or biometric categories, or create **deep fakes**: users must be told |
| Minimal | No additional obligations beyond existing law |
*(EU AI Act proposal)*
- High-risk requirements: **data and data governance; documentation and record-keeping; transparency and information to users; human oversight; robustness, accuracy and security**. They derive from the HLEG Ethics Guidelines, piloted by **350+ organisations**. *(EU AI Act proposal)*
- Innovation support: **regulatory sandboxes** and lighter burdens for SMEs and start-ups. Governance: a **European Artificial Intelligence Board** at EU level plus national authorities. *(EU AI Act proposal)*
- **Penalties (Art. 71):** up to **€30M or 6%** of worldwide turnover for prohibited practices or data-governance failures; **€20M or 4%** for other breaches; **€10M or 2%** for misleading information to authorities. *(EU AI Act proposal)*

## FDA: AI/ML software as a medical device
- Pathways: **510(k)** clearance, **De Novo**, or **premarket approval**. FDA may also review **modifications** depending on their significance or risk to patients. *(FDA)*
- FDA says its traditional framework "was not designed for adaptive" AI/ML, so many changes may need premarket review. *(FDA)*
- Milestones: **Apr 2019** discussion paper on modifications to AI/ML-based SaMD → **Jan 2021** AI/ML SaMD Action Plan → **Mar 2024** cross-centre paper (CBER, CDER, CDRH, OCP). *(FDA)*

## Standards and certification
- **IEEE 7000 series** standards; **IEEE CertifAIEd**, an AI-ethics certification for autonomous and intelligent systems; training in Ethics for AI System Design and **Responsible Procurement of AI**; and *Ethically Aligned Design* (First Edition). *(IEEE)*

## Operational compliance practice
- Take a **holistic**, not piecemeal, approach. Keep up with changing rules. **Map requirements by jurisdiction and application** (e.g. IBM Promontory). Train staff. Build a positive compliance culture. Manage data well. **Engage regulators and industry groups**. *(AI for Regulatory Compliance)*
- Other risks: **security misuse** and **antitrust**, e.g. AI-driven price collusion. *(AI for Regulatory Compliance)*

## Licensing
- Many LLMs have **restrictive licences that forbid using their outputs to train other LLMs**, which limits the choice of teacher model for distillation. *(Inference Optimization)*
- NeMo Guardrails is **Apache 2.0**. Endpoints like NVIDIA Build have **separate terms**, are for evaluation and testing only, and shouldn't receive confidential or personal data. *(NeMo Guardrails GitHub)*

## Coverage gap

- None of the readings give a general framework for software or model licensing. The only licensing points are the distillation-licence caution and the Guardrails Apache 2.0 and NVIDIA Build terms.
- Filled in **Beyond the Guide** (outside the guide's readings): [Licensing for Agents, Models, and Data](../Beyond%20the%20Guide/Licensing%20for%20Agents%2C%20Models%2C%20and%20Data.md)

## Sources

- [Proposal for a Regulation Laying Down Harmonised Rules on Artificial Intelligence (Artificial Intelligence Act)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52021PC0206)
- [Artificial Intelligence and Machine Learning in Software as a Medical Device | FDA](https://www.fda.gov/medical-devices/software-medical-device-samd/artificial-intelligence-and-machine-learning-software-medical-device) — live page returned 404 on 9 Dec 2026; read from the fetch tool's stored copy
- [Ethically Aligned Design | IEEE](https://ethicsinaction.ieee.org/) — redirects to IEEE SA Autonomous and Intelligent Systems initiative page
- [AI for Regulatory Compliance | LeewayHertz](https://www.leewayhertz.com/ai-for-regulatory-compliance/#core-technologies)
- [Mastering LLM Techniques: Inference Optimization](https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/) — listed under Domain 7
- [NVIDIA NeMo Guardrails | GitHub](https://github.com/NVIDIA/NeMo-Guardrails) — now NVIDIA-NeMo/Guardrails
