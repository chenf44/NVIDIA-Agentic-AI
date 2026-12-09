---
subtopic: "8.2"
domain: "8. Run, Monitor, and Maintain"
exam_weight: "5%"
objective: "Track logs, errors, and anomalies for root cause diagnosis."
---

# Logs, Errors, and Root Cause Diagnosis

> **Sub-topic 8.2** · Track logs, errors, and anomalies for root cause diagnosis.

## Tracing multi-call agent requests
- One user request triggers many API calls that aren't linked by default. **Portkey** logs and traces every embedding, completion and other call from one request **under a common trace ID**. *(LangChain + Portkey)*
- Setup: `createHeaders(api_key=PORTKEY_API_KEY, provider="openai", trace_id=TRACE_ID)` → `ChatOpenAI(base_url=PORTKEY_GATEWAY_URL, default_headers=portkey_headers)`, then run the agent as usual (example: an OpenAI tools agent calling `exponentiate` and `multiply`). *(LangChain + Portkey)*
- Extras: **caching** (exact or semantic; up to **20x** lower cost and latency), **retries** (up to 5, exponential backoff), and **tags** to audit interactions. **User feedback can be attached to a trace ID.** *(LangChain + Portkey)*

## Root causes in the data
| Category | Examples |
|---|---|
| **Data processing** | Wrong source version, lost access after a table move, bad SQL (time zones), infrastructure renames breaking hard-coded columns, broken feature code (e.g. a first-ever 100% discount producing negative features) |
| **Schema change** | New granular categories, renamed or reordered fields, unit changes (°C → °F), date formats, a new API provider |
| **Data loss at source** | Logging bug, broken sensor stuck on its last value, API outage, partial loss for one region or OS |
| **Broken upstream models** | One model's bad output becomes another's corrupted feature (recommendation popularity loops, route ETA and ranking) |
*(TDS Monitoring)*
- `Try...Except` blocks can let a model run silently on bad input. Validate **each pipeline step's** inputs and outputs to find where data broke. *(TDS Monitoring)*

## Inference-engine diagnostics (TensorRT-LLM)
| Problem | What to do |
|---|---|
| Build errors after code changes | Rebuild with `--clean` or `rm -r build cpp/build` |
| Wrong intermediate values | `register_network_output(...)`, build with `trtllm-build --enable_debug_output`, run `run.py --debug_mode --use_py_session` |
| Plugin failures | `CUDA_LAUNCH_BLOCKING=1` (synchronous kernels) |
| Shape errors ("unexpected shape", "invalid shape") | Check rank, length and location against build settings; `TLLM_LOG_LEVEL=TRACE` prints the I/O table and optimization profile |
| Build memory errors | Lower max batch and input/output lengths, or enable plugins (`--gpt_attention_plugin`) |
| NCCL errors (multi-GPU) | `docker run --shm-size=1g --ulimit memlock=-1` |
| Slurm/MPI hangs | Prefix with `mpirun -n 1` (always 1, whatever the GPU count) |
*(TensorRT-LLM Troubleshooting)*

## Agent-level root-cause practice
- Traces (whole task) and spans (steps) pinpoint where an error came from across multiple LLM calls, tools and conditional logic. *(MS Production Patterns)*
- Investigate sudden major dips immediately. Keep a documented **troubleshooting framework** and an **alert → action → debug** plan. *(NVIDIA Monitoring Guide)*

## Coverage gap

- The guide's “LangChain Tracing Concepts” page now redirects to a generic overview, so this note relies on Portkey tracing and the Domain 3 Microsoft lesson for traces and spans.
- Filled in **Beyond the Guide** (outside the guide's readings): [Tracing, Logs, and Audit Trails](../Beyond%20the%20Guide/Tracing%2C%20Logs%2C%20and%20Audit%20Trails.md)

## Sources

- [Log, Trace, and Monitor (LangChain + Portkey)](https://python.langchain.com/docs/integrations/providers/portkey/logging_tracing_portkey/) — redirects to docs.langchain.com
- [Monitoring Machine Learning Models in Production: How to Track Data Quality and Integrity](https://towardsdatascience.com/monitoring-machine-learning-models-in-production-how-to-track-data-quality-and-integrity-391435c8a299/)
- [Troubleshooting—TensorRT-LLM](https://nvidia.github.io/TensorRT-LLM/reference/troubleshooting.html)
- [AI Agents for Beginners—Production Patterns | Microsoft](https://microsoft.github.io/ai-agents-for-beginners/10-ai-agents-production/) — listed under Domain 3
- [A Guide to Monitoring Machine Learning Models in Production | NVIDIA](https://developer.nvidia.com/blog/a-guide-to-monitoring-machine-learning-models-in-production)
