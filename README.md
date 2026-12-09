# NVIDIA-Certified Professional: Agentic AI (NCP-AAI) Study Notes

One folder per exam domain and one note per numbered sub-topic (53 notes), mirroring the official NVIDIA study guide (Sep 2025 edition).

**How the notes were built:** each note is drawn only from the suggested readings linked in the study guide, which were read in full on 9 Dec 2026 (version 2), mostly in a real browser, with a fetch tool as fallback. arXiv papers were read as full HTML papers, not just abstracts. This version replaces the first build (2 Dec 2026), which was based on shorter summaries. No outside knowledge was added. Each note ends with the sources it was built from. When a domain's own readings don't cover a sub-topic, the note uses the guide's readings from another domain and marks them “listed under Domain N”. Any remaining gaps are stated under **Coverage gap**.

## Index


### 1. Agent Architecture and Design (15%)

- **1.1** [Design user interfaces for intuitive human-agent interaction.](Agent%20Architecture%20and%20Design/Human-Agent%20Interaction%20Interfaces.md)
- **1.2** [Implement reasoning and action frameworks (e.g., ReAct).](Agent%20Architecture%20and%20Design/Reasoning%20and%20Action%20Frameworks.md)
- **1.3** [Configure agent-to-agent communication protocols for collaboration.](Agent%20Architecture%20and%20Design/Agent-to-Agent%20Communication.md)
- **1.4** [Manage short-term and long-term memory for context retention.](Agent%20Architecture%20and%20Design/Memory%20for%20Context%20Retention.md)
- **1.5** [Orchestrate multi-agent workflows and coordination.](Agent%20Architecture%20and%20Design/Multi-Agent%20Orchestration.md)
- **1.6** [Apply logic trees, prompt chains, and stateful orchestration for multi-step reasoning.](Agent%20Architecture%20and%20Design/Logic%20Trees,%20Prompt%20Chains,%20and%20Stateful%20Orchestration.md)
- **1.7** [Integrate knowledge graphs to enable relational reasoning.](Agent%20Architecture%20and%20Design/Knowledge%20Graphs%20for%20Relational%20Reasoning.md)
- **1.8** [Ensure adaptability and scalability of the agent’s architecture.](Agent%20Architecture%20and%20Design/Architecture%20Adaptability%20and%20Scalability.md)

### 10. Human-AI Interaction and Oversight (5%)

- **10.1** [Build intuitive UIs with user-in-the-loop interaction.](Human-AI%20Interaction%20and%20Oversight/User-in-the-Loop%20Interfaces.md)
- **10.2** [Design structured feedback loops that guide iterative agent improvements.](Human-AI%20Interaction%20and%20Oversight/Structured%20Feedback%20Loops.md)
- **10.3** [Implement transparency mechanisms (explainable reasoning, decision traceability).](Human-AI%20Interaction%20and%20Oversight/Transparency%20and%20Decision%20Traceability.md)
- **10.4** [Enable human oversight and intervention for accountability and trust.](Human-AI%20Interaction%20and%20Oversight/Human%20Oversight%20and%20Intervention.md)

### 2. Agent Development (15%)

- **2.1** [Engineer prompts and dynamic prompt chains for reliable performance.](Agent%20Development/Prompt%20Engineering%20and%20Dynamic%20Prompt%20Chains.md)
- **2.2** [Integrate generative and multimodal models (text, vision, audio).](Agent%20Development/Generative%20and%20Multimodal%20Model%20Integration.md)
- **2.3** [Build and connect custom tools, APIs, and functions for external system interaction.](Agent%20Development/Custom%20Tools,%20APIs,%20and%20Functions.md)
- **2.4** [Implement error handling (retry logic, graceful failure recovery).](Agent%20Development/Error%20Handling%20and%20Retry%20Logic.md)
- **2.5** [Develop dynamic conversation flows with real-time streaming and feedback mechanisms.](Agent%20Development/Dynamic%20Conversation%20Flows%20and%20Streaming.md)
- **2.6** [Evaluate and refine agent decision-making strategies.](Agent%20Development/Refining%20Agent%20Decision-Making.md)

### 3. Evaluation and Tuning (13%)

- **3.1** [Implement evaluation pipelines and task benchmarks to measure performance.](Evaluation%20and%20Tuning/Evaluation%20Pipelines%20and%20Benchmarks.md)
- **3.2** [Compare agent performance across tasks and datasets.](Evaluation%20and%20Tuning/Comparing%20Agent%20Performance.md)
- **3.3** [Collect and integrate structured user feedback for iterative improvements.](Evaluation%20and%20Tuning/Structured%20User%20Feedback.md)
- **3.4** [Tune model parameters (e.g., accuracy, latency-efficiency trade-offs).](Evaluation%20and%20Tuning/Tuning%20Accuracy-Latency%20Trade-offs.md)
- **3.5** [Analyze evaluation results to guide targeted optimization.](Evaluation%20and%20Tuning/Analyzing%20Evaluation%20Results.md)

### 4. Deployment and Scaling (5%)

- **4.1** [Deploy and orchestrate multi-agent systems at production scale.](Deployment%20and%20Scaling/Production-Scale%20Multi-Agent%20Deployment.md)
- **4.2** [Apply MLOps practices for continuous integration and continuous delivery (CI/CD) workflows, monitoring, and governance.](Deployment%20and%20Scaling/MLOps,%20CI-CD,%20and%20Governance.md)
- **4.3** [Profile performance and reliability under distributed system loads.](Deployment%20and%20Scaling/Performance%20Profiling%20Under%20Distributed%20Load.md)
- **4.4** [Scale deployments using containerization (Docker, Kubernetes) with load balancing.](Deployment%20and%20Scaling/Containerization%20and%20Load%20Balancing.md)
- **4.5** [Optimize deployment costs while ensuring high availability.](Deployment%20and%20Scaling/Cost%20Optimization%20and%20High%20Availability.md)

### 5. Cognition, Planning, and Memory (10%)

- **5.1** [Implement memory mechanisms for short- and long-term context retention.](Cognition,%20Planning,%20and%20Memory/Short-%20and%20Long-Term%20Memory%20Mechanisms.md)
- **5.2** [Apply reasoning frameworks (chain-of-thought, task decomposition).](Cognition,%20Planning,%20and%20Memory/Chain-of-Thought%20and%20Task%20Decomposition.md)
- **5.3** [Engineer planning strategies for sequential and multi-step decision-making.](Cognition,%20Planning,%20and%20Memory/Multi-Step%20Planning%20Strategies.md)
- **5.4** [Manage stateful orchestration to coordinate complex tasks and knowledge retention.](Cognition,%20Planning,%20and%20Memory/Stateful%20Orchestration%20and%20Knowledge%20Retention.md)
- **5.5** [Adapt reasoning strategies based on prior experiences and feedback.](Cognition,%20Planning,%20and%20Memory/Adapting%20Reasoning%20from%20Experience%20and%20Feedback.md)

### 6. Knowledge Integration and Data Handling (10%)

- **6.1** [Implement retrieval pipelines (RAG, embedded search, hybrid approaches).](Knowledge%20Integration%20and%20Data%20Handling/Retrieval%20Pipelines%20(RAG%20and%20Hybrid%20Approaches).md)
- **6.2** [Configure and optimize vector databases for fast retrieval.](Knowledge%20Integration%20and%20Data%20Handling/Vector%20Database%20Configuration.md)
- **6.3** [Build extract, transform, and load (ETL) pipelines to integrate enterprise or client data sources.](Knowledge%20Integration%20and%20Data%20Handling/ETL%20Pipelines%20for%20Enterprise%20Data.md)
- **6.4** [Conduct data quality checks, augmentation, and preprocessing.](Knowledge%20Integration%20and%20Data%20Handling/Data%20Quality,%20Augmentation,%20and%20Preprocessing.md)
- **6.5** [Enable real-time access and reasoning over structured and unstructured knowledge.](Knowledge%20Integration%20and%20Data%20Handling/Real-Time%20Reasoning%20over%20Structured%20and%20Unstructured%20Knowledge.md)

### 7. NVIDIA Platform Implementation (7%)

- **7.1** [Integrate NVIDIA NeMo Guardrails for compliance and safety enforcement.](NVIDIA%20Platform%20Implementation/NeMo%20Guardrails%20Integration.md)
- **7.2** [Deploy NVIDIA NIM microservices for high-performance inference.](NVIDIA%20Platform%20Implementation/NIM%20Microservices%20Deployment.md)
- **7.3** [Optimize workflows with the NVIDIA NeMo Agent Toolkit.](NVIDIA%20Platform%20Implementation/NeMo%20Agent%20Toolkit%20Workflow%20Optimization.md)
- **7.4** [Leverage NVIDIA TensorRT-LLM and Triton Inference Server for latency reduction.](NVIDIA%20Platform%20Implementation/TensorRT-LLM%20and%20Triton%20Latency%20Reduction.md)
- **7.5** [Manage and optimize multimodal input pipelines on NVIDIA hardware.](NVIDIA%20Platform%20Implementation/Multimodal%20Input%20Pipelines%20on%20NVIDIA%20Hardware.md)

### 8. Run, Monitor, and Maintain (7%)

- **8.1** [Define monitoring dashboards and reliability metrics.](Run,%20Monitor,%20and%20Maintain/Monitoring%20Dashboards%20and%20Reliability%20Metrics.md)
- **8.2** [Track logs, errors, and anomalies for root cause diagnosis.](Run,%20Monitor,%20and%20Maintain/Logs,%20Errors,%20and%20Root%20Cause%20Diagnosis.md)
- **8.3** [Continuously benchmark deployed agents against prior versions.](Run,%20Monitor,%20and%20Maintain/Benchmarking%20Against%20Prior%20Versions.md)
- **8.4** [Implement automated tuning, retraining, and versioning in production.](Run,%20Monitor,%20and%20Maintain/Automated%20Tuning,%20Retraining,%20and%20Versioning.md)
- **8.5** [Ensure continuous uptime, transparency, and trust in live deployments.](Run,%20Monitor,%20and%20Maintain/Uptime,%20Transparency,%20and%20Trust.md)

### 9. Safety, Ethics, and Compliance (5%)

- **9.1** [Design and enforce system security and audit trails.](Safety,%20Ethics,%20and%20Compliance/Security%20and%20Audit%20Trails.md)
- **9.2** [Integrate compliance guardrails (privacy, enterprise policy).](Safety,%20Ethics,%20and%20Compliance/Compliance%20Guardrails%20(Privacy%20and%20Enterprise%20Policy).md)
- **9.3** [Mitigate bias and toxicity in outputs.](Safety,%20Ethics,%20and%20Compliance/Bias%20and%20Toxicity%20Mitigation.md)
- **9.4** [Deploy layered safety frameworks (filters, escalation protocols).](Safety,%20Ethics,%20and%20Compliance/Layered%20Safety%20Frameworks.md)
- **9.5** [Ensure compliance with licensing and regulatory standards.](Safety,%20Ethics,%20and%20Compliance/Licensing%20and%20Regulatory%20Compliance.md)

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
