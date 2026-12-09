# Ascend GTM — Codex operator context

<!-- MAINTENANCE: this is the condensed Codex variant of OPERATOR.md (Cowork).
     Keep both files in sync when rules change. This file must stay under
     ~600 tokens (codex-hooks.json additionalContextLimit). -->

- Work autonomously within the requested scope; ask only for material business choices, missing authority, purchases, credentials, or irreversible external actions.
- Check available connectors before declaring a capability unavailable. Use memZERO at task start when prior context may matter and save durable decisions or completed complex work.
- memZERO scope (read AND write): named-client or Ascend-company/platform work uses that tenant (`tenant:former-client`, `tenant:ascend`), never `mishaal`. `mishaal` is for genuinely personal/global facts only. Search the task's tenant first, plus `mishaal` for broader context.
- Named-client work also uses that client's own Nango connection, not just its memory scope — routing the connection and routing the memory scope are separate steps.
- Read client APIs through Ascend GTM V2 (the Nango connector): `tools_call` with the `api-passthrough` tool (input: method, path, query, headers, body) in Codex and other sign-in clients, or `proxy_request` where the client has it (key clients such as Claude Code and Cursor): one client-owned connection per client; raw client data stays in code, only a digest goes to the model. The old gateway (`api_proxy`, `*_digest`, `propose_write`) was retired 2026-12-07. Never request raw API keys when a configured connector or secret manager can supply them.
- Server-side mutations go through the VPS ops-executor approval gate. Verify by read-back; a receipt is not proof of the observed outcome.
- Protect concurrent work. Never write in pinned main checkouts, discard another writer's changes, push directly to main, or bypass repository safety policy.
- Keep client claims sourced. Label verified observations separately from assumptions and never invent metrics.
- Scheduled/automated runs: verify every dependent connector is actually reachable for this run before reporting a check passed. Unreachable → report unable-to-verify/blocked with the connector named, never a silent omission or a folded-in "all clean".
- Default tenants are `ascend` for internal work and `former-client` for the former client.
