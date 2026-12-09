---
subtopic: "2.3"
domain: "2. Agent Development"
exam_weight: "15%"
objective: "Build and connect custom tools, APIs, and functions for external system interaction."
---

# Custom Tools, APIs, and Functions

> **Sub-topic 2.3** · Build and connect custom tools, APIs, and functions for external system interaction.

## Agents, tools and actions
- **Agents** decide; **tools** are utilities agents call for well-defined tasks. Splitting them trades **modularity** against **adaptability**. *(Design Considerations)*
- An **action** is the smallest unit of behaviour: invoking a tool, running a method or executing a task. Actions are task-specific, **chosen dynamically** in reasoning systems, and often involve tool calls. *(Design Considerations)*
- Converting class-based agents into LangChain tools turns each task into a callable tool with a defined **input/output schema**. For example, `ColumnNameAgent` becomes a `ColumnNameExtraction` tool that takes column descriptors and returns a dictionary. Reasoning agents then replace hard-coded workflows. *(Design Considerations)*
- Counts by design: the structured version has 6 class-based agents; the LangChain version has 5 tools (ColumnNameExtraction, ChainCreation, EntityExtraction, DataCombination, MetadataExtraction); the hybrid has 6 agents plus 5 tools. *(Design Considerations)*

## Building a tool in the NeMo Agent Toolkit
- Workflows and callable tools are unified under one class: **the function**. An agent can be used as a tool by another agent. *(Improve AI Code Generation)*
- Steps:
  1. `aiq workflow create code_gen_example` scaffolds the project.
  2. Define a config class (`class CodeGenToolConfig(FunctionBaseConfig, name="code_gen_tool")`).
  3. Decorate an async function with `@register_function(config_type=...)`.
  4. Expose it with `yield FunctionInfo.from_fn(fn, description="...")`. *(Improve AI Code Generation)*
- The config's `functions:` block lists tools (e.g. `_type: code_gen_tool` with `max_iterations: 3`). `llms:` lists models and `workflow:` sets the entry point (`_type: react_agent`, `tool_names: [...]`). **Adding a capability such as web search or a calculator means adding a function to the config.** *(Improve AI Code Generation)*
- Built-in example: `functions: wikipedia_search: _type: wiki_search, max_results: 2`. *(Agent Toolkit overview)*
- MCP: use tools from remote **MCP servers** as a client, or publish your own through the MCP or FastMCP server runtime. *(Agent Toolkit overview)*

## Tool calling against enterprise systems
- **Tool-Use and API Action Layer:** agents call external APIs, query databases and trigger workflows using **structured tool schemas, often OpenAPI specifications**. *(Agentic NeMo)*
- The blueprint agent uses **Llama 3.1 70B Instruct NIM tool calling** to retrieve from structured sources (profiles, orders) and unstructured ones (manuals, FAQs). *(Three Building Blocks)*
- Sandboxed execution: the coding agent runs generated code in a **safe code execution sandbox** for safety and control. *(Improve AI Code Generation)*

## When tools misbehave
- Test the tool's output **outside the agent**, then refine its parameters, prompts and naming. *(MS Production Patterns)*
- For failed tool or API calls, add **fallbacks or retries**, e.g. switch from LLM provider A to B. *(MS Production Patterns)*

## Sources

- [Design Considerations of Advanced Agentic AI for Real-World Applications](https://medium.com/@official.indrajit.kar/design-considerations-of-advanced-agentic-ai-for-real-world-applications-c5ef317ba1e1)
- [Improve AI Code Generation Using NVIDIA Agent Intelligence Toolkit](https://developer.nvidia.com/blog/improve-ai-code-generation-using-nvidia-agent-intelligence-toolkit/) — listed under Domains 7 and 10; now titled Improve AI Code Generation Using NVIDIA NeMo Agent Toolkit
- [NVIDIA Agent Intelligence Toolkit Overview](https://docs.nvidia.com/aiqtoolkit/latest/index.html) — now the NeMo Agent Toolkit docs
- [Building Autonomous AI with NVIDIA Agentic NeMo](https://medium.com/@zbabar/building-autonomous-ai-with-nvidia-agentic-nemo-e2992ae58cea) — listed under Domain 1
- [Three Building Blocks for Creating AI Virtual Assistants for Customer Service with an NVIDIA NIM Agent Blueprint](https://developer.nvidia.com/blog/three-building-blocks-for-creating-ai-virtual-assistants-for-customer-service-with-an-nvidia-nim-agent-blueprint/) — listed under Domain 1
- [AI Agents for Beginners—Production Patterns | Microsoft](https://microsoft.github.io/ai-agents-for-beginners/10-ai-agents-production/) — listed under Domain 3
