# Cloudflare Agents SDK for Manus

A focused Manus Skill for building, integrating, debugging, and reviewing Cloudflare Agents SDK applications built on Workers.

## Scope

The Skill routes work involving the `agents` package, Agent classes, Durable Objects, persistent state, routing, RPC, Workflows, WebSockets, chat, MCP integration, and related configuration. It directs version-sensitive questions to current official Cloudflare documentation and adds explicit safeguards for credentials, package installation, external services, cost, remote changes, and deployment.

It is not a general agent-design guide, a standalone MCP-server builder, or a Manus app-development guide.

## Contents

- `SKILL.md` — the Manus-specific workflow and boundaries.
- `references/current-docs-map.md` — entry points to current official Cloudflare documentation.
- `LICENSE.txt` — the Apache License 2.0 text retained from the upstream repository.
- `cloudflare-agents-sdk-v0.1.0.skill` — the importable Manus Skill archive, provided as a GitHub Release asset.

## Verification and limitations

The Manus Skill validator and a structural/manual review passed for the local candidate. The model's real activation, use on an application, Cloudflare runtime execution, and deployment were not tested. No packages were installed and no Cloudflare resources were created.

## Provenance and license

Adapted from [`cloudflare/skills`](https://github.com/cloudflare/skills/tree/0e09df4cdbd66350c9d4d3b07e888fc58b3d229b/skills/agents-sdk) at commit `0e09df4cdbd66350c9d4d3b07e888fc58b3d229b`. The source distribution's Apache-2.0 license text is retained unchanged. The adaptation narrows routing for Manus, adds current-documentation retrieval guidance, and adds permission, privacy, and cost safeguards. Publisher/maintainer proposed for this release: Samuel Martínez Ballesteros (`Smartball17`). This project is not affiliated with or endorsed by Cloudflare, Inc.; Cloudflare names are used only to identify the SDK and upstream source.
