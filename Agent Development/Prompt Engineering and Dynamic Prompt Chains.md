---
subtopic: "2.1"
domain: "2. Agent Development"
exam_weight: "15%"
objective: "Engineer prompts and dynamic prompt chains for reliable performance."
---

# Prompt Engineering and Dynamic Prompt Chains

> **Sub-topic 2.1** · Engineer prompts and dynamic prompt chains for reliable performance.

## Prompts
- A **prompt** is the input the model responds to. It can be an instruction, a question or other input, and can set **constraints** such as tone, style or length. Prompts can also be images, as in image captioning. *(Prompt Engineering and P-Tuning)*
- Response quality "is heavily dependent on the quality of the prompt", so prompts are a main way to customize an LLM for a use case. *(Prompt Engineering and P-Tuning)*
- **Prompt engineering** is designing prompts carefully to get a specific output. *(Prompt Engineering and P-Tuning)*

## Three prompting strategies
| Strategy | How it works | Example from the article |
|---|---|---|
| **Zero-shot** | No examples of expected behaviour | A capital-city question answered wrongly (the answer should have been Paris) |
| **Few-shot** | A few examples before the real question; the model **learns without training** | Fixes the capital-city error |
| **Chain-of-thought (CoT)** | Few-shot examples that **explain their reasoning**, so the model shows its own | Golf-ball logic puzzle answered correctly ("four blue golf balls") |
| **Zero-shot CoT** | A phrase like "Let's think about this logically" with no examples | Also produces correct reasoning |
*(Prompt Engineering and P-Tuning)*
- Try a range of prompts; small wording changes make a large difference. *(Prompt Engineering and P-Tuning)*

## Limits of prompting, and p-tuning
- Prompting allows only a **few examples**, which limits control, and examples must be **prepended**, which uses up the **token budget**. *(Prompt Engineering and P-Tuning)*
- Full fine-tuning of very large models (e.g. 530B parameters, about 5,300× BERT) is slow and expensive. *(Prompt Engineering and P-Tuning)*
- **P-tuning (prompt tuning)** is parameter-efficient. A **small trainable model** encodes the prompt and produces task-specific **virtual tokens**, which are prepended to the prompt. After tuning, the tokens sit in a **lookup table** that replaces the small model at inference. *(Prompt Engineering and P-Tuning)*
- Benefits: far fewer resources than fine-tuning, tuning as fast as **about 20 minutes**, and separate tuned versions per task stored cheaply. *(Prompt Engineering and P-Tuning)*
- Why one LLM beats an ensemble of BERT models plus a dialog manager: more flexible, needs less task-specific data, and avoids one MLOps pipeline per model. A new skill comes from p-tuning instead of building a new pipeline. *(Prompt Engineering and P-Tuning)*

## Dynamic prompt chains in agents
- Custom prompts drive the ReAct cycle (Thought → Action → Action Input → Observation → Final Answer), so the agent picks tools at run time. *(Design Considerations)*
- A chain-building agent (`ChainCreationAgent`) uses LangChain and a local LLM to build a chain for named-entity recognition, and a later agent applies it. *(Design Considerations)*
- In the toolkit's ReAct agent, the prompt variables `tools` and `tool_names` are **filled automatically** from the tools in the config. *(Launching the UI)*

## Making prompts reliable
| Symptom | Prompt-side fix |
|---|---|
| Inconsistent task performance | Refine the prompt and make objectives clear; split into subtasks across agents |
| Poor tool calls | Refine tool parameters, prompts and **tool names** |
| Inconsistent multi-agent results | Make each agent's prompt **specific and distinct** |
*(MS Production Patterns)*
- Agent 6 in the fraud pipeline **adjusts each agent's prompt** from analyst overrides and fraud labels. *(Catch Me If You Can)*

## Sources

- [An Introduction to Large Language Models: Prompt Engineering and P-Tuning | NVIDIA Technical Blog](https://developer.nvidia.com/blog/an-introduction-to-large-language-models-prompt-engineering-and-p-tuning/)
- [Design Considerations of Advanced Agentic AI for Real-World Applications](https://medium.com/@official.indrajit.kar/design-considerations-of-advanced-agentic-ai-for-real-world-applications-c5ef317ba1e1)
- [Launching the NVIDIA Agent Intelligence Toolkit API Server and User Interface (1.1)](https://docs.nvidia.com/nemo/agent-toolkit/1.1/quick-start/launching-ui.html) — listed under Domain 3
- [AI Agents for Beginners—Production Patterns | Microsoft](https://microsoft.github.io/ai-agents-for-beginners/10-ai-agents-production/) — listed under Domain 3
- [Catch Me If You Can: A Multi-Agent Framework for Financial Fraud Detection](https://medium.com/@mariaprokofieva/catch-me-if-you-can-a-multi-agent-framework-for-financial-fraud-detection-03faa7caba7c) — listed under Domain 1
