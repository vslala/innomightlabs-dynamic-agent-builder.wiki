# Platform Architecture

The platform architecture designs explain how requests move through the agent runtime, durable execution, background work, and memory.

## Agent runtime and execution

| Design | Status | Focus |
| --- | --- | --- |
| [Agent runtime refactor](LLD-agent-runtime-refactor) | 📝 Proposed | Message-to-prompt execution seams and defects |
| [Async chat turns](LLD-async-chat-turns) | 📝 Proposed | Turns that survive navigation and replay SSE transcripts |
| [Async tool runtime](LLD-async-tool-runtime) | See page | Concurrent and resilient tool execution |
| [Durable agent orchestration](LLD-durable-agent-orchestration) | See page | Durable orchestration model |
| [LLM model fallback](LLM-Model-Fallback) | ✅ Implemented | Stored models keep working when vendors retire or withhold them |

## Memory and background processing

Continue with [Memory](Memory-Index) for user-scoped memory blocks and the Dream Framework, or [Delivery and operations](Delivery-and-Operations-Index) for scheduling and execution operations.
