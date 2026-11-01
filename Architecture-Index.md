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

## Security and administrative policy

| Design | Status | Focus |
| --- | --- | --- |
| [Owner-scoped security exceptions](LLD-owner-scoped-security-exceptions) | 📝 Proposed | Backend-managed owner/account/origin grants for REST automations without disabling private-network protections |

## Documents and knowledge

| Design | Status | Focus |
| --- | --- | --- |
| [Documents](LLD-documents) | 🚧 In progress | Reading, storing and serving files for knowledge bases, conversations and agents; Docling in the CLI runner, owner-scoped storage, reverse-order deletion, the Documents skill |
| [Message references and tool families](LLD-message-references-and-tool-families) | 🚧 In progress | Messages carry references with a kind (documents first); tool families are offered when a reference of their kind is in the conversation or their condition holds (a linked KB); the Documents skill becomes core tools |

## Memory and background processing

Continue with [Memory](Memory-Index) for user-scoped memory blocks and the Dream Framework, or [Delivery and operations](Delivery-and-Operations-Index) for scheduling and execution operations.
