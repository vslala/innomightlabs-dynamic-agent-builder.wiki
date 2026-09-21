# Automations

Automation designs cover the workflow data model, editor, execution engine, dynamic values, and operational reliability.

## Foundation and execution

| Design | Status | Focus |
| --- | --- | --- |
| [Automations backend module](LLD-automations-module) | ✅ Implemented | Graph entities, DynamoDB records, routes, validation, and run persistence |
| [Async automation test runs](LLD-async-automation-test-run) | See page | Detached test execution outside API Gateway time limits |
| [Automation skill actions](LLD-automation-skill-actions) | See page | Direct manifest-declared skill actions |
| [Unified skill automation actions](LLD-unified-skill-automation-actions) | See page | Shared manifest source of truth |
| [Foreach construct](LLD-automation-foreach-construct) | See page | Iteration semantics in workflow graphs |
| [Run heartbeats](LLD-automation-run-heartbeats) | See page | Liveness and stale-run handling |
| [Automation marketplace](LLD-automation-marketplace) | See page | Discovery and sharing concept |

## Authoring experience

| Design | Status | Focus |
| --- | --- | --- |
| [Workflow editor redesign](LLD-automation-workflow-editor-redesign) | ✅ Implemented | Linear WHEN → THEN → IF workspace |
| [Smart values](LLD-automation-smart-values) | ✅ Implemented | Stable `context.steps` references and templates |
| [Original automation builder](LLD-automation-builder-frontend) | 📦 Historical | React Flow design superseded by the workflow editor redesign |
