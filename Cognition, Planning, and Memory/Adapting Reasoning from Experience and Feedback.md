---
subtopic: "5.5"
domain: "5. Cognition, Planning, and Memory"
exam_weight: "10%"
objective: "Adapt reasoning strategies based on prior experiences and feedback."
---

# Adapting Reasoning from Experience and Feedback

> **Sub-topic 5.5** · Adapt reasoning strategies based on prior experiences and feedback.

## Learning from experience without retraining
- **System non-parametric long-term memory** (reflection and refinement) learns from successes and failures, reuses good strategies and avoids repeating mistakes. *(Memory survey)*
| Method | How it uses experience |
|---|---|
| **Buffer of Thoughts** | Distils past chains of thought into reusable **thought templates** |
| **Agent Workflow Memory** | Stores reusable **workflows** to guide later tasks |
| **Think-in-Memory** | Generates new thoughts from conversation history |
| **GITM** | Reuses **reference plans** from memory |
| **Voyager** | Builds a **skill library** refined by environment feedback |
| **Retroformer** | Recent trajectories as short-term memory; reflections on failures as long-term memory |
| **ExpeL** | Abstracts insights by comparing successes and failures |
*(Memory survey)*
- **Reflection as a form of RL:** feedback updates the agent through **textual self-reflection**, not weight changes, and works as short- and long-term memory via the prompt. There's **no proof it converges** to the goal. *(Planning survey)*
- **Reflexion** adds an evaluator and self-reflection on error. **CRITIC** checks with external tools. **LEMA** collects mistakes, has GPT-4 correct them, then fine-tunes. *(Planning survey)*
- **Embodied memory:** fine-tune on the agent's own experience with PEFT (LoRA, QLoRA, **P-tuning**), e.g. AgentTuning. *(Planning survey)*
- **Procedural memory** stores learned sequences, often trained with **reinforcement learning**, so tasks run without reprocessing from scratch. *(IBM AI Agent Memory)*

## Learning from feedback with training (NVIDIA)
- **NeMo RL:** an open-source **post-training** library for scaling RL on multimodal models (LLMs, VLMs). Algorithms: **GRPO, PPO, SFT, DPO, reward models, on-policy distillation and multi-teacher on-policy distillation (MOPD)**, plus DAPO, CISPO, ProRLv2 and GDPO. *(NeMo RL)*
- Agentic examples: **custom reward environments** for GRPO, and **two-stage SWE RL** that turns Qwen3-30B-A3B-Thinking into a SWE-bench agent through end-to-end agentic RL. *(NeMo RL)*
- Scale and speed: Slurm or Kubernetes clusters, **async GRPO and PPO**, Eagle3 speculative decoding for rollouts, FP8, quantization-aware RL, NVFP4, and OpenTelemetry observability. *(NeMo RL)*
- **NeMo lifecycle:** **NeMo Gym** scores agents in simulated tasks; NeMo RL post-trains; **NeMo Compass** prioritizes fixes from agent evidence; **NeMo Relay** turns traces into improvements; NeMo scales **data flywheels** on enterprise data. *(NVIDIA NeMo)*

## Sources

- [Understanding the Planning of LLM Agents: A Survey | HTML version](https://arxiv.org/html/2504.15965v1) — link resolves to the paper “From Human Memory to AI Memory: A Survey on Memory Mechanisms in the Era of LLMs”
- [Understanding the Planning of LLM Agents: A Survey | arXiv:2402.02716](https://arxiv.org/abs/2402.02716) — abstract page only
- [AI Agent Memory | IBM](https://www.ibm.com/think/topics/ai-agent-memory)
- [NeMo RL Documentation](https://docs.nvidia.com/nemo/rl/latest/index.html)
- [NVIDIA NeMo](https://www.nvidia.com/en-us/ai-data-science/products/nemo/)
