# Documentation Guide

| Field | Value |
| --- | --- |
| Status | ✅ Active convention |
| Owner | InnomightLabs Engineering |
| Last reviewed | 2026-09-21 |

## Purpose

This wiki is the curated reader hub for product plans, architecture, and low-level designs. The codebase copies under `api/docs/`, `spa/docs/`, and `docs/` remain maintained alongside their matching wiki pages. Use the sidebar or a domain index to find a design rather than browsing the Git file list.

## What belongs here

- Product and technical plans that guide cross-cutting work.
- Architecture and LLDs with decisions, constraints, implementation maps, rollout, and validation.
- Historical and superseded designs that explain why current code has its shape.

## What stays with code

Keep executable or package-local contracts with the code they govern, including:

- [`api/src/skills/SKILL_MANIFEST.md`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/api/src/skills/SKILL_MANIFEST.md)
- [`api/src/skills/CONTRIBUTION.md`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/api/src/skills/CONTRIBUTION.md)
- [`api/src/agents/architectures/CONTRIBUTING.md`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/api/src/agents/architectures/CONTRIBUTING.md)
- Package READMEs, scripts’ operational READMEs, and local-development instructions.

## Creating or updating a page

1. Start from [LLD Template](LLD-Template).
2. Select the owning domain and add the page to its index and the curated sidebar if it is a primary design.
3. Include status, owner, last-reviewed date, scope, and implementation links.
4. Link to current code with absolute URLs in the main repository. Use a commit permalink only when documenting historical behavior at a specific revision.
5. Update both the owning local document and its matching wiki page in the same change as an implementation that materially changes an approved design.

## Lifecycle

Use one lifecycle label near the top of every maintained page:

- ✅ **Implemented** — shipped behavior.
- 🚧 **In progress** — active implementation.
- 📝 **Proposed** — not yet shipped.
- 📦 **Historical** — retained context.
- ↪ **Superseded** — link immediately to the replacement.

The design behind this wiki is [GitHub Wiki Documentation Hub](LLD-github-wiki-documentation-hub).

Maintain the paired local document and wiki page together. The local copy keeps design material close to the implementation; the wiki copy provides curated navigation and a reader-friendly presentation. When a design changes, update both copies in the same pull request and keep their status, decision, and Mermaid diagrams aligned.
