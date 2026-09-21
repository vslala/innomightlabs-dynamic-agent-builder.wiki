# System Overview

| Field | Value |
| --- | --- |
| Status | ✅ Living overview |
| Owner | InnomightLabs Engineering |
| Last reviewed | 2026-09-21 |
| Source | [Main repository](https://github.com/vslala/innomightlabs-dynamic-agent-builder) |

InnomightLabs is an agent platform for creating, configuring, and operating AI agents with long-term memory, skills, automations, and embeddable chat experiences.

```mermaid
flowchart LR
    User[Dashboard user or widget visitor] --> SPA[React SPA and widget]
    SPA --> API[FastAPI API]
    API --> Agents[Agent runtime]
    Agents --> Skills[Skills and integrations]
    Agents --> Memory[Core and archival memory]
    API --> Automations[Automation workflows]
    Automations --> Scheduler[Scheduler]
    API --> Storage[DynamoDB and managed services]
    API --> Infra[Terraform-managed infrastructure]
```

*The SPA and widget are client boundaries; the API coordinates agent, automation, memory, and integration behavior.*

## Major components

| Component | Responsibility | Primary code |
| --- | --- | --- |
| API | HTTP boundary, domain routers, agent orchestration, persistence | [`api/`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/tree/main/api) |
| SPA | Dashboard, automation authoring, account/user experience | [`spa/`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/tree/main/spa) |
| Widget | Embeddable chat experience | [`spa/widget/`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/tree/main/spa/widget) |
| Infrastructure | AWS resources, deployment configuration, delivery scripts | [`terraform/`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/tree/main/terraform) |

## Read next

- [Platform architecture](Architecture-Index)
- [Automations](Automations-Index)
- [Skills and integrations](Skills-and-Integrations-Index)
- [Delivery and operations](Delivery-and-Operations-Index)
