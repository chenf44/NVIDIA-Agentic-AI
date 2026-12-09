# NVIDIA-Certified Professional: Agentic AI (NCP-AAI) Study Notes

One folder per exam domain and one note per numbered sub-topic (53 notes), mirroring the official NVIDIA study guide (Sep 2025 edition).

**How the notes were built:** each note is drawn only from the suggested readings linked in the study guide, which were read in full on 9 Dec 2026 (version 2), mostly in a real browser, with a fetch tool as fallback. arXiv papers were read as full HTML papers, not just abstracts. This version replaces the first build (2 Dec 2026), which was based on shorter summaries. No outside knowledge was added. Each note ends with the sources it was built from. When a domain's own readings don't cover a sub-topic, the note uses the guide's readings from another domain and marks them “listed under Domain N”. Any remaining gaps are stated under **Coverage gap**.

## Extra material

- [NCA-AIIO Cheat Sheet](Cheat%20Sheets/NCA-AIIO%20Cheat%20Sheet.md): a plain-English cheat sheet for the NVIDIA NCA-AIIO (AI Infrastructure and Operations) exam. It is separate from the NCP-AAI notes and is **not** limited to the study guide's readings.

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
