# NVIDIA-Certified Professional: Agentic AI (NCP-AAI) Study Notes

Study notes for the NVIDIA NCP-AAI exam: one note for each of the 53 sub-topics in the official study guide, extra notes for the topics the guide's readings leave out, and exam-prep material (practice questions and a one-page review per domain).

> **Not affiliated with NVIDIA.** This is an independent study resource. The notes summarise third-party sources, which are cited in every note and remain the property of their owners. Exam details change, so confirm them on [NVIDIA's certification page](https://www.nvidia.com/en-eu/learn/certification/agentic-ai-professional/) before you book.

Based on the **September 2025 edition** of the study guide. Readings were last checked on **9 Dec 2026**.

## Start here

| If you want to… | Go to |
|---|---|
| Learn a topic from the official readings | The domain folders below (one note per sub-topic) |
| Fill the gaps the readings leave | [Beyond the Guide](Beyond%20the%20Guide/) — outside knowledge, clearly labelled |
| Test yourself | [Practice Questions](Exam%20Prep/Practice%20Questions.md) — 35 original questions with explanations and traps |
| Revise in the last week | [Quick Review](Exam%20Prep/Quick%20Review.md) — keyword-to-answer tables per domain |

**Suggested order:** study the domains by weight (1, 2, 3 and 4 first), then do the practice questions. For each wrong answer, read the linked note and add the trap to your own notes. Finish with the quick review.

## The exam at a glance

| | |
|---|---|
| Questions | 60–70, multiple choice |
| Time | 120 minutes |
| Price | US$200 |
| Delivery | Online, remotely proctored (Certiverse account needed) |
| Validity | Two years; recertify by retaking the exam |
| Recommended experience | 1–2 years in AI/ML roles plus hands-on production agentic AI work |

Source: [NVIDIA certification page](https://www.nvidia.com/en-eu/learn/certification/agentic-ai-professional/), checked 9 Dec 2026.

### Domain weights

Weights follow [NVIDIA's certification page](https://www.nvidia.com/en-eu/learn/certification/agentic-ai-professional/) (checked 9 Dec 2026), and the `exam_weight` field in every note uses the same values.

| Domain | % of exam | What it covers |
|---|---|---|
| 1. [Agent Architecture and Design](Agent%20Architecture%20and%20Design/) | 15% | Foundational structuring and design of agentic AI systems: how agents interact, reason and communicate |
| 2. [Agent Development](Agent%20Development/) | 15% | Practical building, integration and enhancement of agents |
| 3. [Evaluation and Tuning](Evaluation%20and%20Tuning/) | 13% | Measuring, comparing and optimizing agent performance |
| 4. [Deployment and Scaling](Deployment%20and%20Scaling/) | 13% | Operationalizing and scaling agentic systems |
| 5. [Cognition, Planning, and Memory](Cognition%2C%20Planning%2C%20and%20Memory/) | 10% | Reasoning strategies, decision-making and memory management |
| 6. [Knowledge Integration and Data Handling](Knowledge%20Integration%20and%20Data%20Handling/) | 10% | Integrating external knowledge and managing diverse data types |
| 7. [NVIDIA Platform Implementation](NVIDIA%20Platform%20Implementation/) | 7% | Using NVIDIA's AI hardware and software platforms for agentic AI |
| 8. [Run, Monitor, and Maintain](Run%2C%20Monitor%2C%20and%20Maintain/) | 5% | Operating, monitoring and maintaining agentic systems after deployment |
| 9. [Safety, Ethics, and Compliance](Safety%2C%20Ethics%2C%20and%20Compliance/) | 5% | Responsible operation, ethical standards, and legal and regulatory compliance |
| 10. [Human-AI Interaction and Oversight](Human-AI%20Interaction%20and%20Oversight/) | 5% | Systems that support effective human oversight of and interaction with agents |

The September 2025 study guide PDF listed different weights for two domains (Deployment and Scaling 5%, Run, Monitor, and Maintain 7%). The certification page is newer, so this repo uses it.

## How this repo differs

This repo uses the same folder-per-domain, note-per-sub-topic layout as [emrekuruu/nvidia-NCP-AAI-study-notes](https://github.com/emrekuruu/nvidia-NCP-AAI-study-notes), which inspired it. What it adds:

- **Every reading re-read in full** (Dec 2026), with an inline citation on every point.
- **Coverage gaps flagged** in 19 notes, then filled separately in [Beyond the Guide](Beyond%20the%20Guide/), so source-only content and outside knowledge never mix.
- **Broken and misleading guide links audited** (listed below).
- **Exam prep:** original practice questions and a per-domain quick review.

## Index of notes

Notes marked *has a coverage gap* say what the readings don't cover and link to the Beyond the Guide note that fills it.

**1. Agent Architecture and Design** (15%)

- [1.1 Human-Agent Interaction Interfaces](Agent%20Architecture%20and%20Design/Human-Agent%20Interaction%20Interfaces.md)
- [1.2 Reasoning and Action Frameworks](Agent%20Architecture%20and%20Design/Reasoning%20and%20Action%20Frameworks.md)
- [1.3 Agent-to-Agent Communication](Agent%20Architecture%20and%20Design/Agent-to-Agent%20Communication.md)
- [1.4 Memory for Context Retention](Agent%20Architecture%20and%20Design/Memory%20for%20Context%20Retention.md)
- [1.5 Multi-Agent Orchestration](Agent%20Architecture%20and%20Design/Multi-Agent%20Orchestration.md)
- [1.6 Logic Trees, Prompt Chains, and Stateful Orchestration](Agent%20Architecture%20and%20Design/Logic%20Trees%2C%20Prompt%20Chains%2C%20and%20Stateful%20Orchestration.md) — *has a coverage gap*
- [1.7 Knowledge Graphs for Relational Reasoning](Agent%20Architecture%20and%20Design/Knowledge%20Graphs%20for%20Relational%20Reasoning.md) — *has a coverage gap*
- [1.8 Architecture Adaptability and Scalability](Agent%20Architecture%20and%20Design/Architecture%20Adaptability%20and%20Scalability.md)

**2. Agent Development** (15%)

- [2.1 Prompt Engineering and Dynamic Prompt Chains](Agent%20Development/Prompt%20Engineering%20and%20Dynamic%20Prompt%20Chains.md)
- [2.2 Generative and Multimodal Model Integration](Agent%20Development/Generative%20and%20Multimodal%20Model%20Integration.md) — *has a coverage gap*
- [2.3 Custom Tools, APIs, and Functions](Agent%20Development/Custom%20Tools%2C%20APIs%2C%20and%20Functions.md)
- [2.4 Error Handling and Retry Logic](Agent%20Development/Error%20Handling%20and%20Retry%20Logic.md)
- [2.5 Dynamic Conversation Flows and Streaming](Agent%20Development/Dynamic%20Conversation%20Flows%20and%20Streaming.md) — *has a coverage gap*
- [2.6 Refining Agent Decision-Making](Agent%20Development/Refining%20Agent%20Decision-Making.md)

**3. Evaluation and Tuning** (13%)

- [3.1 Evaluation Pipelines and Benchmarks](Evaluation%20and%20Tuning/Evaluation%20Pipelines%20and%20Benchmarks.md)
- [3.2 Comparing Agent Performance](Evaluation%20and%20Tuning/Comparing%20Agent%20Performance.md) — *has a coverage gap*
- [3.3 Structured User Feedback](Evaluation%20and%20Tuning/Structured%20User%20Feedback.md)
- [3.4 Tuning Accuracy-Latency Trade-offs](Evaluation%20and%20Tuning/Tuning%20Accuracy-Latency%20Trade-offs.md)
- [3.5 Analyzing Evaluation Results](Evaluation%20and%20Tuning/Analyzing%20Evaluation%20Results.md)

**4. Deployment and Scaling** (13%)

- [4.1 Production-Scale Multi-Agent Deployment](Deployment%20and%20Scaling/Production-Scale%20Multi-Agent%20Deployment.md) — *has a coverage gap*
- [4.2 MLOps, CI-CD, and Governance](Deployment%20and%20Scaling/MLOps%2C%20CI-CD%2C%20and%20Governance.md) — *has a coverage gap*
- [4.3 Performance Profiling Under Distributed Load](Deployment%20and%20Scaling/Performance%20Profiling%20Under%20Distributed%20Load.md)
- [4.4 Containerization and Load Balancing](Deployment%20and%20Scaling/Containerization%20and%20Load%20Balancing.md)
- [4.5 Cost Optimization and High Availability](Deployment%20and%20Scaling/Cost%20Optimization%20and%20High%20Availability.md)

**5. Cognition, Planning, and Memory** (10%)

- [5.1 Short- and Long-Term Memory Mechanisms](Cognition%2C%20Planning%2C%20and%20Memory/Short-%20and%20Long-Term%20Memory%20Mechanisms.md)
- [5.2 Chain-of-Thought and Task Decomposition](Cognition%2C%20Planning%2C%20and%20Memory/Chain-of-Thought%20and%20Task%20Decomposition.md)
- [5.3 Multi-Step Planning Strategies](Cognition%2C%20Planning%2C%20and%20Memory/Multi-Step%20Planning%20Strategies.md)
- [5.4 Stateful Orchestration and Knowledge Retention](Cognition%2C%20Planning%2C%20and%20Memory/Stateful%20Orchestration%20and%20Knowledge%20Retention.md)
- [5.5 Adapting Reasoning from Experience and Feedback](Cognition%2C%20Planning%2C%20and%20Memory/Adapting%20Reasoning%20from%20Experience%20and%20Feedback.md)

**6. Knowledge Integration and Data Handling** (10%)

- [6.1 Retrieval Pipelines (RAG and Hybrid Approaches)](Knowledge%20Integration%20and%20Data%20Handling/Retrieval%20Pipelines%20%28RAG%20and%20Hybrid%20Approaches%29.md) — *has a coverage gap*
- [6.2 Vector Database Configuration](Knowledge%20Integration%20and%20Data%20Handling/Vector%20Database%20Configuration.md) — *has a coverage gap*
- [6.3 ETL Pipelines for Enterprise Data](Knowledge%20Integration%20and%20Data%20Handling/ETL%20Pipelines%20for%20Enterprise%20Data.md) — *has a coverage gap*
- [6.4 Data Quality, Augmentation, and Preprocessing](Knowledge%20Integration%20and%20Data%20Handling/Data%20Quality%2C%20Augmentation%2C%20and%20Preprocessing.md)
- [6.5 Real-Time Reasoning over Structured and Unstructured Knowledge](Knowledge%20Integration%20and%20Data%20Handling/Real-Time%20Reasoning%20over%20Structured%20and%20Unstructured%20Knowledge.md)

**7. NVIDIA Platform Implementation** (7%)

- [7.1 NeMo Guardrails Integration](NVIDIA%20Platform%20Implementation/NeMo%20Guardrails%20Integration.md)
- [7.2 NIM Microservices Deployment](NVIDIA%20Platform%20Implementation/NIM%20Microservices%20Deployment.md) — *has a coverage gap*
- [7.3 NeMo Agent Toolkit Workflow Optimization](NVIDIA%20Platform%20Implementation/NeMo%20Agent%20Toolkit%20Workflow%20Optimization.md)
- [7.4 TensorRT-LLM and Triton Latency Reduction](NVIDIA%20Platform%20Implementation/TensorRT-LLM%20and%20Triton%20Latency%20Reduction.md)
- [7.5 Multimodal Input Pipelines on NVIDIA Hardware](NVIDIA%20Platform%20Implementation/Multimodal%20Input%20Pipelines%20on%20NVIDIA%20Hardware.md)

**8. Run, Monitor, and Maintain** (5%)

- [8.1 Monitoring Dashboards and Reliability Metrics](Run%2C%20Monitor%2C%20and%20Maintain/Monitoring%20Dashboards%20and%20Reliability%20Metrics.md)
- [8.2 Logs, Errors, and Root Cause Diagnosis](Run%2C%20Monitor%2C%20and%20Maintain/Logs%2C%20Errors%2C%20and%20Root%20Cause%20Diagnosis.md) — *has a coverage gap*
- [8.3 Benchmarking Against Prior Versions](Run%2C%20Monitor%2C%20and%20Maintain/Benchmarking%20Against%20Prior%20Versions.md) — *has a coverage gap*
- [8.4 Automated Tuning, Retraining, and Versioning](Run%2C%20Monitor%2C%20and%20Maintain/Automated%20Tuning%2C%20Retraining%2C%20and%20Versioning.md) — *has a coverage gap*
- [8.5 Uptime, Transparency, and Trust](Run%2C%20Monitor%2C%20and%20Maintain/Uptime%2C%20Transparency%2C%20and%20Trust.md)

**9. Safety, Ethics, and Compliance** (5%)

- [9.1 Security and Audit Trails](Safety%2C%20Ethics%2C%20and%20Compliance/Security%20and%20Audit%20Trails.md) — *has a coverage gap*
- [9.2 Compliance Guardrails (Privacy and Enterprise Policy)](Safety%2C%20Ethics%2C%20and%20Compliance/Compliance%20Guardrails%20%28Privacy%20and%20Enterprise%20Policy%29.md)
- [9.3 Bias and Toxicity Mitigation](Safety%2C%20Ethics%2C%20and%20Compliance/Bias%20and%20Toxicity%20Mitigation.md)
- [9.4 Layered Safety Frameworks](Safety%2C%20Ethics%2C%20and%20Compliance/Layered%20Safety%20Frameworks.md) — *has a coverage gap*
- [9.5 Licensing and Regulatory Compliance](Safety%2C%20Ethics%2C%20and%20Compliance/Licensing%20and%20Regulatory%20Compliance.md) — *has a coverage gap*

**10. Human-AI Interaction and Oversight** (5%)

- [10.1 User-in-the-Loop Interfaces](Human-AI%20Interaction%20and%20Oversight/User-in-the-Loop%20Interfaces.md) — *has a coverage gap*
- [10.2 Structured Feedback Loops](Human-AI%20Interaction%20and%20Oversight/Structured%20Feedback%20Loops.md)
- [10.3 Transparency and Decision Traceability](Human-AI%20Interaction%20and%20Oversight/Transparency%20and%20Decision%20Traceability.md)
- [10.4 Human Oversight and Intervention](Human-AI%20Interaction%20and%20Oversight/Human%20Oversight%20and%20Intervention.md) — *has a coverage gap*

## How the notes were built

each note is drawn only from the suggested readings linked in the study guide, which were read in full on 9 Dec 2026 (version 2), mostly in a real browser, with a fetch tool as fallback. arXiv papers were read as full HTML papers, not just abstracts. This version replaces the first build (2 Dec 2026), which was based on shorter summaries. No outside knowledge was added. Each note ends with the sources it was built from. When a domain's own readings don't cover a sub-topic, the note uses the guide's readings from another domain and marks them “listed under Domain N”. Any remaining gaps are stated under **Coverage gap**.

## Guide links that could not be used

- All NVIDIA DLI course pages (Building Agentic AI Applications with LLMs, Building RAG Agents With LLMs, Evaluating RAG and Semantic Search Systems, Deploying RAG Pipelines for Production at Scale, Adding New Knowledge to LLMs): course pages render with empty objectives and outlines (checked with a fetch tool and in a real browser). (learn.nvidia.com)
- MCP Agent Memory Types, Management, Implementation (Domain 5): redirects to a BytePlus product page; article no longer available. (https://www.byteplus.com/en/topic/542179?title=mcp-agent-memory-types-management-implementation)
- Deploy Inference Workloads With NVIDIA NIM (Domain 7): redirects to the Run:ai docs home page; article no longer available. (https://docs.run.ai/v2.20/Researcher/workloads/inference/nim-inference/)
- Time-Weighted Retriever (Domain 8): redirects to the generic LangChain JS overview. (https://js.langchain.com/docs/integrations/retrievers/time-weighted-retriever/)
- LangChain Tracing Concepts (Domain 8): redirects to the generic LangChain overview. (https://python.langchain.com/docs/concepts/tracing/)
- LangChain Structured Outputs Concepts (Domain 8): redirects to the generic LangChain overview. (https://python.langchain.com/docs/concepts/structured_outputs/)
- NeMo curation best practices (Domain 7): read on 2 Dec 2026; by 9 Dec it redirected to a 404 page, so the Domain 7 note keeps the facts read on 2 Dec. (https://docs.nvidia.com/nemo-framework/user-guide/latest/datacuration/bestpractices.html)
- AI and ML in Software as a Medical Device, FDA (Domain 9): live page returned 404 on 9 Dec 2026; the note uses the fetch tool's stored copy. (https://www.fda.gov/medical-devices/software-medical-device-samd/artificial-intelligence-and-machine-learning-software-medical-device)
- Responsible AI Revisited (Domain 9): member-only Medium story; only the intro is visible. (https://medium.com/@adnanmasood/responsible-ai-revisited-critical-changes-and-updates-since-our-2023-playbook-0c1610d57f37)
- NVIDIA Agent Intelligence Toolkit FAQ (Domain 3): redirects to the toolkit overview page, which is used instead. (https://docs.nvidia.com/aiqtoolkit/latest/resources/faq.html)

## Things to know about the guide's links

- *Large Language Models Are in Context Learners* (arXiv:2310.10501) actually opens the **NeMo Guardrails** paper.
- *Understanding the Planning of LLM Agents: A Survey | HTML version* (arXiv 2504.15965) actually opens a **memory-mechanisms** survey.
- *Agentic AI: Towards Autonomous AI Agents* (arXiv:2502.05439) actually opens a paper on **agentic crews for financial-services modeling and model risk management**.
- The **Agent Intelligence Toolkit / AIQ Toolkit** is now the **NeMo Agent Toolkit**, which its docs say is deprecated as of Oct 2026 (EOL end of 2026) in favour of NeMo Relay, Helix and Fabric.
- The **NeMo GitHub** repo now focuses on speech (ASR, TTS, speech LLMs).
- The guide's domain heading “Knowledge Integration, and Data Handling” is used without the stray comma as the folder name.

## License

The text in this repository is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You may share and adapt it with attribution. Linked and cited third-party material stays under its owners' terms.
