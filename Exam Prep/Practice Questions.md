# Practice Questions

Original questions written for this repo, in the style of scenario-based exam questions. They are **not** NVIDIA exam items. Each one is tagged with the sub-topic(s) it tests and links to the note to revise.

**How to use them:** answer first, then open the answer. For every wrong answer, read the linked note and write down the trap in your own words.

Tip for reading any question: find the real ask (usually the last sentence), cross out the scene-setting, and underline the words that decide the answer.

## Domain 1: Agent Architecture and Design

### Q1. A company runs 40 specialised agents across six GPU nodes. Messages between agents must survive the loss of any single node, and no single component may limit throughput. Which design fits best?

- **A.** A replicated broker cluster: agents publish and subscribe to events, and consumers are idempotent
- **B.** Agents write tasks to a shared database table and poll it every two seconds
- **C.** Each agent keeps a persistent gRPC connection to every other agent
- **D.** One message broker VM routes all messages by topic

<details><summary>Answer</summary>

**A.** A distributed broker cluster keeps copies of messages (reliability) and spreads load (performance). Idempotent consumers make at-least-once delivery safe.

**Trap:** D sounds professional, but "one broker" is a single point of failure and a bottleneck — the weakness the notes list for centralized orchestration.

**Revise:** [1.5 Multi-Agent Orchestration](../Agent%20Architecture%20and%20Design/Multi-Agent%20Orchestration.md) · [1.3 Agent-to-Agent Communication](../Agent%20Architecture%20and%20Design/Agent-to-Agent%20Communication.md) · [Inter-Agent Messaging Patterns](../Beyond%20the%20Guide/Inter-Agent%20Messaging%20Patterns.md)

</details>

### Q2. Three companies in a supply chain each run their own agent systems and need them to collaborate on orders. Which orchestration type describes this?

- **A.** Decentralized
- **B.** Federated
- **C.** Hierarchical
- **D.** Centralized

<details><summary>Answer</summary>

**B.** Federated orchestration is agent systems collaborating across organizations; it depends on interoperability and shared standards.

**Trap:** Decentralized means autonomous agents within one system sharing information, not separate organizations.

**Revise:** [1.5 Multi-Agent Orchestration](../Agent%20Architecture%20and%20Design/Multi-Agent%20Orchestration.md)

</details>

### Q3. A team wants agents to choose tools at run time based on what they observe, adapting to new inputs without retraining. They accept that debugging will be harder. Which design matches?

- **A.** A rules engine with if-then routing only
- **B.** Class-based agents called in a fixed, hard-coded order
- **C.** A ReAct agent that picks tools through Thought → Action → Observation
- **D.** A nightly batch pipeline with fixed steps

<details><summary>Answer</summary>

**C.** ReAct chooses tools by reasoning at run time, which is fully adaptable but harder to debug than a fixed sequence.

**Trap:** B is transparent and easy to debug, but not adaptive — the opposite trade-off.

**Revise:** [1.2 Reasoning and Action Frameworks](../Agent%20Architecture%20and%20Design/Reasoning%20and%20Action%20Frameworks.md) · [2.6 Refining Agent Decision-Making](../Agent%20Development/Refining%20Agent%20Decision-Making.md)

</details>

### Q4. In NVIDIA's customer-service blueprint, what happens at the end of a conversation so the customer doesn't have to repeat themselves next time?

- **A.** The model is fine-tuned on the conversation overnight
- **B.** Nothing is stored; each session starts fresh for privacy
- **C.** The full transcript is appended to the system prompt of every future session
- **D.** The agent summarizes the conversation, records sentiment, and stores the history in a structured database for retrieval next session

<details><summary>Answer</summary>

**D.** The blueprint summarizes, records sentiment, and stores history; the next session retrieves it as context.

**Trap:** C doesn't scale (context limits, cost); A is far too slow and expensive for per-customer memory.

**Revise:** [1.4 Memory for Context Retention](../Agent%20Architecture%20and%20Design/Memory%20for%20Context%20Retention.md) · [5.1 Short- and Long-Term Memory Mechanisms](../Cognition%2C%20Planning%2C%20and%20Memory/Short-%20and%20Long-Term%20Memory%20Mechanisms.md)

</details>

## Domain 2: Agent Development

### Q5. An agent's call to an internal API returns HTTP 401 Unauthorized. What should the retry logic do?

- **A.** Retry once immediately, then with back-off
- **B.** Not retry: fail fast and surface the error, because the fault isn't transient
- **C.** Open the circuit breaker for all callers
- **D.** Retry with exponential back-off and jitter

<details><summary>Answer</summary>

**B.** Retry 429 and 5xx. Most 4xx responses (400, 401, 403, 404) won't succeed if repeated, so retrying only adds load and delay.

**Trap:** D is the right strategy for transient faults — but a 401 isn't one.

**Revise:** [2.4 Error Handling and Retry Logic](../Agent%20Development/Error%20Handling%20and%20Retry%20Logic.md)

</details>

### Q6. The agent framework retries each tool call 3 times, and the HTTP client inside the tool also retries 3 times. What's the problem, and the fix?

- **A.** Retries multiply (up to 9 attempts per call); let the lower layer fail fast and report up, and set a retry budget
- **B.** The client should retry forever so the agent never sees an error
- **C.** Replace retries with a longer timeout
- **D.** No problem; more retries always improve reliability

<details><summary>Answer</summary>

**A.** Layered retries multiply load on a struggling service. Keep one retry layer, cap total retries with a budget, and send exhausted work to a dead-letter queue.

**Trap:** B is an antipattern: endless retries cause cascading failures.

**Revise:** [2.4 Error Handling and Retry Logic](../Agent%20Development/Error%20Handling%20and%20Retry%20Logic.md)

</details>

### Q7. A circuit breaker is Half-Open and lets a trial request through. The request fails. What happens next?

- **A.** The breaker is removed until an engineer resets it
- **B.** The breaker closes and resets its failure counter
- **C.** The breaker stays Half-Open and sends more trial requests
- **D.** The breaker returns to Open and restarts its timeout timer

<details><summary>Answer</summary>

**D.** In Half-Open, a set number of successes closes the breaker; any failure sends it back to Open with the timer restarted.

**Trap:** B describes what happens after enough successes, not a failure.

**Revise:** [2.4 Error Handling and Retry Logic](../Agent%20Development/Error%20Handling%20and%20Retry%20Logic.md)

</details>

### Q8. You need task-specific behaviour for several tasks. Few-shot examples are using up the token budget, and full fine-tuning is too expensive. Which technique fits?

- **A.** Add more few-shot examples
- **B.** Full fine-tuning of the model for each task
- **C.** P-tuning: a small trainable model produces task-specific virtual tokens
- **D.** Zero-shot chain-of-thought

<details><summary>Answer</summary>

**C.** P-tuning is parameter-efficient: virtual tokens are learned per task and stored cheaply, without retraining the whole model.

**Trap:** D changes how the model reasons, not what task-specific behaviour it has.

**Revise:** [2.1 Prompt Engineering and Dynamic Prompt Chains](../Agent%20Development/Prompt%20Engineering%20and%20Dynamic%20Prompt%20Chains.md)

</details>

### Q9. A RAG system must search technical manuals that contain both text and complex assembly diagrams, by meaning, across both. Which indexing strategy fits best?

- **A.** Classify images with a CNN and use the labels to filter text results
- **B.** OCR the diagrams, index only the extracted text, and discard the images
- **C.** Embed text and diagrams with a multimodal model (e.g. CLIP or SigLIP) into one shared vector space
- **D.** Store images as blobs and match keywords from nearby text

<details><summary>Answer</summary>

**C.** A shared embedding space makes text and images comparable, so a text query can retrieve a diagram (cross-modal retrieval).

**Trap:** B throws away what the diagram shows; D and A aren't semantic search over images.

**Revise:** [2.2 Generative and Multimodal Model Integration](../Agent%20Development/Generative%20and%20Multimodal%20Model%20Integration.md) · [6.1 Retrieval Pipelines (RAG and Hybrid Approaches)](../Knowledge%20Integration%20and%20Data%20Handling/Retrieval%20Pipelines%20%28RAG%20and%20Hybrid%20Approaches%29.md) · [Multimodal Models and Embeddings](../Beyond%20the%20Guide/Multimodal%20Models%20and%20Embeddings.md)

</details>

## Domain 3: Evaluation and Tuning

### Q10. Your offline evaluation set runs in CI and the agent passes it every time, but users keep reporting new failure types. What's the best fix?

- **A.** Raise the pass threshold on the existing set
- **B.** Switch to a larger model
- **C.** Stop offline evaluation and rely only on user feedback
- **D.** Close the loop: add new failure cases from production to the offline dataset

<details><summary>Answer</summary>

**D.** The evaluation loop is: evaluate offline → deploy → monitor online → collect failures → add them to the offline set → refine → repeat.

**Trap:** A only makes a stale test set stricter; it still misses the new failure types.

**Revise:** [3.1 Evaluation Pipelines and Benchmarks](../Evaluation%20and%20Tuning/Evaluation%20Pipelines%20and%20Benchmarks.md)

</details>

### Q11. Version B scores 74% and version A 71% on the same 120 questions. A manager wants to ship B. What should you do first?

- **A.** Compute error bars and compare the two versions question by question (paired), before deciding
- **B.** Rerun A only, to check it wasn't unlucky
- **C.** Ship whichever version is cheaper
- **D.** Ship B; 3 points is a clear win

<details><summary>Answer</summary>

**A.** On 120 questions, a 3-point gap can be noise. A paired comparison with standard errors shows whether the difference is real.

**Trap:** D treats a point estimate as certain.

**Revise:** [3.2 Comparing Agent Performance](../Evaluation%20and%20Tuning/Comparing%20Agent%20Performance.md) · [Comparing Agents with Statistics](../Beyond%20the%20Guide/Comparing%20Agents%20with%20Statistics.md)

</details>

### Q12. Most user queries are simple, but every query goes to a large reasoning model, so latency and cost are high. What's the most direct fix?

- **A.** Add more GPUs
- **B.** A router that sends simple queries to small fast models and only complex ones to the large model
- **C.** Increase max tokens
- **D.** Disable streaming

<details><summary>Answer</summary>

**B.** A router model (LLM, SLM or serverless function) matches each query to the cheapest model that can handle it.

**Trap:** A adds cost without fixing the mismatch between query difficulty and model size.

**Revise:** [3.4 Tuning Accuracy-Latency Trade-offs](../Evaluation%20and%20Tuning/Tuning%20Accuracy-Latency%20Trade-offs.md)

</details>

### Q13. Which of these is an implicit feedback signal?

- **A.** A written complaint
- **B.** A thumbs-down
- **C.** A 2-star rating
- **D.** The user immediately rephrasing the same question

<details><summary>Answer</summary>

**D.** Implicit feedback is inferred from behaviour: rephrasing, repeated queries, retry clicks. The others are explicit.

**Trap:** A thumbs-down is explicit, even though it's quick.

**Revise:** [3.3 Structured User Feedback](../Evaluation%20and%20Tuning/Structured%20User%20Feedback.md)

</details>

## Domain 4: Deployment and Scaling

### Q14. Triton serves an LLM on Kubernetes. Which metric best drives the Horizontal Pod Autoscaler?

- **A.** Average CPU utilisation
- **B.** GPU temperature
- **C.** Ratio of request queue time to compute time
- **D.** Number of running pods

<details><summary>Answer</summary>

**C.** When queue time exceeds compute time (ratio above 1), requests are waiting, so HPA should add replicas.

**Trap:** A: CPU load says little about GPU inference pressure.

**Revise:** [4.4 Containerization and Load Balancing](../Deployment%20and%20Scaling/Containerization%20and%20Load%20Balancing.md)

</details>

### Q15. A multi-node agent deployment has unexplained delays between the CPU launching work and the GPU running it. Which tool gives a system-wide timeline to find the cause?

- **A.** NVIDIA Nsight Compute
- **B.** NVIDIA Nsight Systems
- **C.** Prometheus with Grafana
- **D.** NVIDIA DCGM

<details><summary>Answer</summary>

**B.** Nsight Systems shows CPU and GPU activity on one timeline, including multi-node analysis.

**Trap:** DCGM monitors GPU health and utilisation but has no timeline; Nsight Compute profiles a single kernel.

**Revise:** [4.3 Performance Profiling Under Distributed Load](../Deployment%20and%20Scaling/Performance%20Profiling%20Under%20Distributed%20Load.md)

</details>

### Q16. To save money, a team trains on the fewest GPUs possible. DGX Cloud Benchmarking suggests what about this choice?

- **A.** More GPUs can cut training time dramatically for only slightly more total cost; check the time-cost trade-off
- **B.** GPU count doesn't affect cost
- **C.** Use CPUs instead
- **D.** It's always cheapest

<details><summary>Answer</summary>

**A.** Example: Llama 3 70B on 1T tokens took 97% less time for only 2.6% more cost with more GPUs. Compare total cost, not hourly price.

**Trap:** D confuses hourly price with total cost of ownership.

**Revise:** [4.5 Cost Optimization and High Availability](../Deployment%20and%20Scaling/Cost%20Optimization%20and%20High%20Availability.md)

</details>

### Q17. Many small inference workloads each use a fraction of an A100. How do you raise utilisation without sharing memory between them?

- **A.** Multi-Instance GPU (MIG): split the A100 into up to seven isolated instances
- **B.** Time-slice them with no isolation
- **C.** Buy smaller GPUs
- **D.** Run them all in one container

<details><summary>Answer</summary>

**A.** MIG partitions one A100 into up to seven isolated GPU instances for finer-grained scaling.

**Trap:** B shares the GPU but without memory isolation.

**Revise:** [4.4 Containerization and Load Balancing](../Deployment%20and%20Scaling/Containerization%20and%20Load%20Balancing.md) · [4.5 Cost Optimization and High Availability](../Deployment%20and%20Scaling/Cost%20Optimization%20and%20High%20Availability.md)

</details>

## Domain 5: Cognition, Planning, and Memory

### Q18. Which technique generates several reasoning paths and picks the answer by majority vote?

- **A.** Reflexion
- **B.** CoT with self-consistency (CoT-SC)
- **C.** LLM+P
- **D.** MemGPT

<details><summary>Answer</summary>

**B.** CoT-SC is a multi-plan selection method: sample several chains and vote.

**Trap:** Reflexion refines after failure; it doesn't vote across samples.

**Revise:** [5.3 Multi-Step Planning Strategies](../Cognition%2C%20Planning%2C%20and%20Memory/Multi-Step%20Planning%20Strategies.md)

</details>

### Q19. A logistics planner must produce plans that are guaranteed to satisfy strict formal constraints. Which approach fits best?

- **A.** Episodic memory
- **B.** Zero-shot chain-of-thought
- **C.** An external planner: the LLM translates the task into PDDL and a classical planner solves it
- **D.** A larger context window

<details><summary>Answer</summary>

**C.** External planner-aided methods (e.g. LLM+P) add completeness, stability and interpretability.

**Trap:** B can produce plausible but invalid plans.

**Revise:** [5.3 Multi-Step Planning Strategies](../Cognition%2C%20Planning%2C%20and%20Memory/Multi-Step%20Planning%20Strategies.md)

</details>

### Q20. A financial advisor agent should recall a client's specific past investment decisions and how they turned out. Which memory type is this?

- **A.** Procedural
- **B.** Short-term
- **C.** Semantic
- **D.** Episodic

<details><summary>Answer</summary>

**D.** Episodic memory stores specific past events with actions and outcomes.

**Trap:** Semantic memory holds facts and rules, not personal events.

**Revise:** [5.1 Short- and Long-Term Memory Mechanisms](../Cognition%2C%20Planning%2C%20and%20Memory/Short-%20and%20Long-Term%20Memory%20Mechanisms.md)

</details>

### Q21. An agent should learn from its failures between attempts without updating model weights. Which approach fits?

- **A.** Full fine-tuning after every failure
- **B.** Reflexion: textual self-reflection stored as memory
- **C.** Increasing temperature
- **D.** Removing the failed tool

<details><summary>Answer</summary>

**B.** Reflexion adds an evaluator and self-reflection, using feedback as text in memory rather than weight changes.

**Trap:** A changes weights and is far too costly per failure.

**Revise:** [5.5 Adapting Reasoning from Experience and Feedback](../Cognition%2C%20Planning%2C%20and%20Memory/Adapting%20Reasoning%20from%20Experience%20and%20Feedback.md)

</details>

## Domain 6: Knowledge Integration and Data Handling

### Q22. Users search with exact part numbers like "VX-2201" and also with natural-language questions. Pure vector search misses many part numbers. What should you add?

- **A.** Hybrid search: keyword (BM25) plus vector, fused with Reciprocal Rank Fusion
- **B.** A longer context window
- **C.** Fine-tuning the LLM on part numbers
- **D.** A bigger embedding model

<details><summary>Answer</summary>

**A.** Keyword search is strong on exact tokens; vector search on meaning. RRF fuses the ranked lists without normalising scores.

**Trap:** Note: the guide's own reading uses "hybrid" for RAG + fine-tuning; check which meaning the options use.

**Revise:** [6.1 Retrieval Pipelines (RAG and Hybrid Approaches)](../Knowledge%20Integration%20and%20Data%20Handling/Retrieval%20Pipelines%20%28RAG%20and%20Hybrid%20Approaches%29.md) · [Hybrid Search and Reranking](../Beyond%20the%20Guide/Hybrid%20Search%20and%20Reranking.md)

</details>

### Q23. An agent needs deep domain terminology and also facts that change daily. Which approach fits?

- **A.** Prompting only
- **B.** RAG only
- **C.** Fine-tuning only
- **D.** RAFT: fine-tune for domain language, plus RAG for current facts

<details><summary>Answer</summary>

**D.** Fine-tuning gives consistent domain style and terminology; RAG keeps facts current without retraining.

**Trap:** C can't keep up with daily changes.

**Revise:** [6.5 Real-Time Reasoning over Structured and Unstructured Knowledge](../Knowledge%20Integration%20and%20Data%20Handling/Real-Time%20Reasoning%20over%20Structured%20and%20Unstructured%20Knowledge.md) · [6.1 Retrieval Pipelines (RAG and Hybrid Approaches)](../Knowledge%20Integration%20and%20Data%20Handling/Retrieval%20Pipelines%20%28RAG%20and%20Hybrid%20Approaches%29.md)

</details>

### Q24. An HNSW index returns too few relevant results. Latency has headroom, and you can't rebuild the index today. What do you change?

- **A.** Raise M
- **B.** Raise efConstruction
- **C.** Raise ef (the search-time parameter)
- **D.** Switch to FLAT

<details><summary>Answer</summary>

**C.** ef is set at search time: higher ef raises recall at some latency cost, with no rebuild.

**Trap:** M and efConstruction are build parameters and need a rebuild.

**Revise:** [6.2 Vector Database Configuration](../Knowledge%20Integration%20and%20Data%20Handling/Vector%20Database%20Configuration.md) · [Vector Index Tuning](../Beyond%20the%20Guide/Vector%20Index%20Tuning.md)

</details>

### Q25. A numeric sensor column has thousands of values equal to 999. Which data quality check catches this?

- **A.** Language identification
- **B.** Schema check
- **C.** Disguised missing values check
- **D.** Deduplication

<details><summary>Answer</summary>

**C.** Values like 999, "N/A" or "undefined" are often placeholders for missing data and must be scanned for explicitly.

**Trap:** A schema check passes: 999 is a valid number.

**Revise:** [6.4 Data Quality, Augmentation, and Preprocessing](../Knowledge%20Integration%20and%20Data%20Handling/Data%20Quality%2C%20Augmentation%2C%20and%20Preprocessing.md)

</details>

## Domain 7: NVIDIA Platform Implementation

### Q26. Compliance requires that no unchecked text reaches users, but the app must still stream. How do you configure NeMo Guardrails output rails?

- **A.** Disable output rails while streaming
- **B.** Only use input rails
- **C.** Leave defaults
- **D.** Set rails.output.streaming.stream_first to false so each chunk is checked before delivery

<details><summary>Answer</summary>

**D.** By default (stream_first: true) chunks are delivered before checking; setting it to false checks each chunk first.

**Trap:** C is the trap: the default streams first and checks after.

**Revise:** [7.1 NeMo Guardrails Integration](../NVIDIA%20Platform%20Implementation/NeMo%20Guardrails%20Integration.md)

</details>

### Q27. On Triton, what usually gives the biggest throughput gain for a model served without batching?

- **A.** Enable dynamic batching
- **B.** Reduce the number of model instances to one
- **C.** Lower concurrency to 1
- **D.** Disable the metrics port

<details><summary>Answer</summary>

**A.** Dynamic batching groups requests on the server; in the guide's example it raised throughput from about 73 to 272 inferences/s.

**Trap:** C is the setting for minimum latency, not maximum throughput.

**Revise:** [7.4 TensorRT-LLM and Triton Latency Reduction](../NVIDIA%20Platform%20Implementation/TensorRT-LLM%20and%20Triton%20Latency%20Reduction.md)

</details>

### Q28. Long-context requests at high batch sizes run out of GPU memory because KV-cache memory is wasted by fragmentation. Which technique targets this directly?

- **A.** FlashAttention
- **B.** PagedAttention
- **C.** Speculative decoding
- **D.** Pipeline parallelism

<details><summary>Answer</summary>

**B.** PagedAttention stores the KV cache in non-contiguous fixed-size blocks, reducing waste and allowing larger batches.

**Trap:** FlashAttention speeds up attention computation; it doesn't manage KV-cache allocation.

**Revise:** [7.4 TensorRT-LLM and Triton Latency Reduction](../NVIDIA%20Platform%20Implementation/TensorRT-LLM%20and%20Triton%20Latency%20Reduction.md)

</details>

### Q29. A NIM container re-downloads its model every time it restarts. What fixes this?

- **A.** Use a smaller model
- **B.** Change the port
- **C.** Increase the timeout
- **D.** Mount a local cache directory into the container (e.g. -v $LOCAL_NIM_CACHE:/opt/nim/.cache)

<details><summary>Answer</summary>

**D.** Mounting a local cache persists the downloaded weights across restarts.

**Revise:** [7.2 NIM Microservices Deployment](../NVIDIA%20Platform%20Implementation/NIM%20Microservices%20Deployment.md) · [Deploying a NIM Container](../Beyond%20the%20Guide/Deploying%20a%20NIM%20Container.md)

</details>

## Domain 8: Run, Monitor, and Maintain

### Q30. One user request triggers many LLM, retrieval and tool calls, and one of them fails intermittently. What makes root-cause diagnosis practical?

- **A.** Restarting the service nightly
- **B.** Larger log files
- **C.** Tracing: link every call under one trace ID with a span per step
- **D.** More retries

<details><summary>Answer</summary>

**C.** A trace groups all calls behind a request; spans show which step failed or was slow.

**Trap:** D hides the failure instead of explaining it.

**Revise:** [8.2 Logs, Errors, and Root Cause Diagnosis](../Run%2C%20Monitor%2C%20and%20Maintain/Logs%2C%20Errors%2C%20and%20Root%20Cause%20Diagnosis.md) · [Tracing, Logs, and Audit Trails](../Beyond%20the%20Guide/Tracing%2C%20Logs%2C%20and%20Audit%20Trails.md)

</details>

### Q31. A large evaluation run keeps hitting the model provider's rate limits. Which is NOT a remedy?

- **A.** A concurrency cap on the evaluation
- **B.** Raising concurrency so the run finishes sooner
- **C.** A client-side rate limiter
- **D.** Exponential back-off retries

<details><summary>Answer</summary>

**B.** C, D and A all reduce or smooth the request rate. Raising concurrency makes rate-limit errors worse.

**Revise:** [8.3 Benchmarking Against Prior Versions](../Run%2C%20Monitor%2C%20and%20Maintain/Benchmarking%20Against%20Prior%20Versions.md)

</details>

## Domain 9: Safety, Ethics, and Compliance

### Q32. Which order matches a layered safety framework with NeMo Guardrails?

- **A.** Input moderation (e.g. jailbreak check) → dialog/topical rails → execution rails (e.g. fact-checking) → output moderation
- **B.** Only output moderation, since it sees the final answer
- **C.** Only a strong system prompt
- **D.** Output moderation → input moderation → dialog rails

<details><summary>Answer</summary>

**A.** Each layer catches different failures; the user gets a response only after passing both input and output moderation.

**Trap:** B misses jailbreaks and harmful tool use that happen before the final answer.

**Revise:** [9.4 Layered Safety Frameworks](../Safety%2C%20Ethics%2C%20and%20Compliance/Layered%20Safety%20Frameworks.md)

</details>

### Q33. You plan to distil a large teacher model into your own small student model for a commercial product. What must you check first?

- **A.** Whether the teacher's licence restricts using its outputs to train other models
- **B.** Whether the student fits on one GPU
- **C.** Nothing; outputs are always free to use
- **D.** Only the teacher's accuracy

<details><summary>Answer</summary>

**A.** Some model licences forbid training other models on their outputs; check before distilling.

**Trap:** C is the trap: output-use rules differ by licence.

**Revise:** [9.5 Licensing and Regulatory Compliance](../Safety%2C%20Ethics%2C%20and%20Compliance/Licensing%20and%20Regulatory%20Compliance.md) · [7.4 TensorRT-LLM and Triton Latency Reduction](../NVIDIA%20Platform%20Implementation/TensorRT-LLM%20and%20Triton%20Latency%20Reduction.md) · [Licensing for Agents, Models, and Data](../Beyond%20the%20Guide/Licensing%20for%20Agents%2C%20Models%2C%20and%20Data.md)

</details>

## Domain 10: Human-AI Interaction and Oversight

### Q34. An agent can delete customer records. Deletions must never happen without a human's sign-off. What's the right design?

- **A.** A warning in the system prompt
- **B.** An interrupt on the delete tool: pause, persist state, and resume only after a human approves, edits or rejects the call
- **C.** Log deletions and review them weekly
- **D.** Let the agent decide based on confidence

<details><summary>Answer</summary>

**B.** Human-in-the-loop on specific high-risk tools, with state persisted while waiting, matches tiered oversight.

**Trap:** C reviews after the damage is done.

**Revise:** [10.4 Human Oversight and Intervention](../Human-AI%20Interaction%20and%20Oversight/Human%20Oversight%20and%20Intervention.md) · [10.1 User-in-the-Loop Interfaces](../Human-AI%20Interaction%20and%20Oversight/User-in-the-Loop%20Interfaces.md) · [Escalation and Human Oversight in Practice](../Beyond%20the%20Guide/Escalation%20and%20Human%20Oversight%20in%20Practice.md)

</details>

### Q35. Auditors need to understand why an agent made each decision. Which pair of mechanisms fits best?

- **A.** Removing human reviewers
- **B.** Higher temperature and longer prompts
- **C.** Explainable reasoning (e.g. visible chain-of-thought or XAI tools) and an audit trail of every decision
- **D.** Faster GPUs and caching

<details><summary>Answer</summary>

**C.** Explainability shows how a decision was reached; audit trails record every AI-driven decision for later review.

**Revise:** [10.3 Transparency and Decision Traceability](../Human-AI%20Interaction%20and%20Oversight/Transparency%20and%20Decision%20Traceability.md)

</details>
