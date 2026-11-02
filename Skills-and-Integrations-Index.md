# Skills and Integrations

Skills extend agent and automation behavior. Integrations cover provider authentication, external-agent connectivity, and artifact generation.

## Provider and agent integrations

- [OpenAI OAuth provider](LLD-openai-oauth-provider)
- [OpenAI OAuth / Codex explainer](BLOG-openai-oauth-codex-integration)
- [Google Drive Skill v1](LLD-google-drive-skill-v1)
- [Google Mail Skill Actions](LLD-google-mail-skill-actions)
- [Google Ads Manager Skill and On-Demand Action Disclosure](LLD-google-ads-manager-skill)
- [WordPress Search Post Reading](LLD-wordpress-search-post-reading) - A post's full content through the REST API (`content.rendered`) as Markdown, by id from search
- [MCP Provider Catalog](LLD-mcp-provider-catalog)
- [MCP Connector Machinery](LLD-mcp-connector-machinery)
- [Social Cross-Posting](LLD-social-cross-posting) - 📝 Proposed: social connectors (a Social tab beside MCPs); publish one post everywhere from an automation the agent triggers
- [Threads, Instagram and Facebook Pages](LLD-meta-social-networks) - 🚧 In progress (Facebook Pages built): the Meta networks on the Social tab with LinkedIn's flow; token renewal, public image URLs, reading own posts (`recent_posts`), Meta deauthorize/data-deletion callbacks
- [Action Consent](LLD-action-consent) - 🚧 In progress: the person approves, edits, always allows or rejects what a tool does for them; automation steps approved when built
- [Agent2Agent designs](Agent2Agent-Index)

## Runtime and artifact skills

- [CLI Executor Skill Architecture](LLD-cli-executor-skill-architecture)
- [REST Template Skill](LLD-rest-template-skill)
- [Tool Command Execution](LLD-tool-command-execution)
- [Upload File Artifact Skill](LLD-upload-file-artifact-skill)
- [Browser Studio Skill](LLD-browser-studio-skill) - 🚧 In progress: inspect pages and record site walkthroughs, render HTML motion-graphics scenes, compose videos, upload as artifacts
- [HTML Report Skill](LLD-html-report-skill)
- [League Insights HTML Report Skill](LLD-league-insights-html-report-skill)
- [Artifact and report index](Artifacts-and-Reports-Index)

Code-local skill contracts remain in the main repository’s [`api/src/skills/`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/tree/main/api/src/skills) directory.
