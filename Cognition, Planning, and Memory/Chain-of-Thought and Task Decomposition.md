---
subtopic: "5.2"
domain: "5. Cognition, Planning, and Memory"
exam_weight: "10%"
objective: "Apply reasoning frameworks (chain-of-thought, task decomposition)."
---

# Chain-of-Thought and Task Decomposition

> **Sub-topic 5.2** · Apply reasoning frameworks (chain-of-thought, task decomposition).

## Chain-of-thought (CoT)
- A prompting technique that uses **examples or instructions** so the LLM solves problems step by step and returns the **intermediate steps** with the answer. *(Codecademy CoT)*
| Variant | How it works | Trade-off |
|---|---|---|
| **Zero-shot CoT** | Instruction only: "Let's think step by step", "Solve this problem step by step" | Steps may look correct but not make sense |
| **Few-shot CoT** | Worked examples with reasoning in the prompt | More accurate, but examples must be hand-made per question type |
| **Auto-CoT** | Build a varied question set → **cluster** with sentence embeddings and cosine similarity → generate reasoning for 1–2 per cluster with zero-shot CoT → put them in the prompt | Fully automated; studies show it often beats both |
*(Codecademy CoT)*
- Example: "5+7+9−12" without CoT returns only "9"; with "Solve this problem step by step" it returns numbered steps. Implement with LangChain `PromptTemplate`. *(Codecademy CoT)*
- Limits: gains appear mainly in **large** models. Small models can produce **plausible but wrong** reasoning that does worse than a standard prompt. *(Codecademy CoT)*

## Task decomposition (planning survey)
- **Divide and conquer:** break a complex task into sub-goals, then plan each one. Representative works: **CoT, ReAct, HuggingGPT**. *(Planning survey)*
| Style | How | Examples | Pros / cons |
|---|---|---|---|
| **Decomposition-first** | Split into all sub-goals, then plan each | HuggingGPT (LLM as controller choosing Hugging Face models), **Plan-and-Solve** ("Let's first devise a plan" → "Let's carry out the plan"), ProgPrompt (tasks as code) | Stays tied to the original task, less forgetting; but an error in one step needs extra mechanisms to recover |
| **Interleaved** | Reveal one or two sub-tasks at a time | CoT, Zero-shot CoT, **ReAct** (alternates Thought and Action), PAL and PoT (reason in code), Visual ChatGPT | Adapts to feedback, more fault-tolerant; long trajectories can cause hallucination and goal drift |
*(Planning survey)*
- Costs: decomposition adds **reasoning time and compute**. With dozens of sub-tasks, **context length** limits planning and trajectories get forgotten. *(Planning survey)*
- CoT **embeds** reasoning in planning; ReAct **decouples** reasoning (Thought) from planning (Action). *(Planning survey)*

## In NVIDIA-oriented designs
- The planning and reasoning layer uses **chain-of-thought prompting and task decomposition** to produce structured multi-step plans instead of one-turn answers. *(Agentic NeMo)*
- The agent planning module combines **task (and question) decomposition** with **reflection or critique**. ReAct, Reflexion, CoT and Graph of Thought strengthen it. *(arXiv:2502.05439)*
- Benchmark costs from the survey: on ALFWorld, ReAct success was 0.57 vs Reflexion 0.71, but Reflexion cost about **$220 vs $152**. More reasoning means more spending. *(Planning survey)*

## Sources

- [Chain-of-Thought (CoT) Prompting | Codecademy](https://www.codecademy.com/article/chain-of-thought-cot-prompting) — listed under Domain 10
- [Understanding the Planning of LLM Agents: A Survey | arXiv:2402.02716](https://arxiv.org/abs/2402.02716) — abstract page only
- [Building Autonomous AI with NVIDIA Agentic NeMo](https://medium.com/@zbabar/building-autonomous-ai-with-nvidia-agentic-nemo-e2992ae58cea) — listed under Domain 1
- [Agentic AI: Towards Autonomous Artificial Intelligence Agents (arXiv:2502.05439)](https://arxiv.org/abs/2502.05439) — listed under Domain 1; link resolves to the paper “Agentic AI Systems Applied to tasks in Financial Services: Modeling and model risk management crews”
