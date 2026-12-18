# Current Cloudflare Agents documentation

Use official Cloudflare documentation for current APIs, product status, configuration, migrations, limits, and pricing. Start at the [Agents documentation](https://developers.cloudflare.com/agents/) or its [complete documentation index](https://developers.cloudflare.com/agents/llms.txt). Open only the pages relevant to the user's task, and record the access date and the package/runtime version being checked.

## Verified topic pages

- [Store and sync Agent state](https://developers.cloudflare.com/agents/runtime/lifecycle/state/): `initialState`, `setState`, client-originated state changes, SQLite persistence, and client synchronization.
- [Durable execution with fibers](https://developers.cloudflare.com/agents/runtime/execution/durable-execution/): `runFiber`, snapshots, recovery after eviction, and the distinction between recovery and automatic retries.

## Finding other pages

For setup, Wrangler configuration, Agent lifecycle, routing, RPC, WebSockets, chat, client SDK, Workflows, MCP, authentication, observability, or migration questions, search the official index for the exact topic and package version. If a referenced page has moved, follow current Cloudflare documentation links rather than recreating the URL from memory.

Before discussing a Cloudflare or provider charge, locate current official pricing for the exact product and usage pattern. If price cannot be verified, say so and offer a local or mock alternative. Do not create an account, enable billing, or deploy resources as part of documentation lookup.
