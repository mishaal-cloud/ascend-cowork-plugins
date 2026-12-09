---
name: ascend-doctrine
description: Ascend GTM operating doctrine — Mishaal's identity, tool-check-first rule, memZERO memory protocol, Nango API routing, and execution style. Load at the start of any Ascend GTM task, client work (former-client), or when unsure what tools/access are available.
---

Read and follow the operator context at `${CLAUDE_PLUGIN_ROOT}/context/OPERATOR.md`.

Summary of the non-negotiables:

1. **Never declare a capability missing without checking connectors first.** GitHub,
   Gmail, Slack, Vercel, Ascend GTM V2 (the Nango MCP), and memZERO memory are
   typically already connected.
2. **Search memZERO memory before asking Mishaal for context; save corrections and
   decisions back to it.** Applies to reads and writes alike: named-client or
   Ascend-company/platform work uses `tenant:<slug>` (incl. `tenant:ascend`), never `mishaal`.
3. **Client API work goes through Ascend GTM V2** (the Nango connector: `proxy_request` where the client has it (key clients such as Claude Code and Cursor), otherwise `tools_call` with the `api-passthrough` tool (sign-in clients such as Cowork, Claude.ai, Codex)), one client-owned connection per client, raw data stays in code and
   only a digest goes to the model. The old gateway (`api_proxy`, `*_digest`,
   `propose_write`) is retired; server-side mutations use the VPS ops-executor approval gate.
4. **Repository changes use a feature branch and PR/CI** — never commit or push directly to main; verify the current surface can safely do the work.
5. **Direct output, autonomous execution, verified claims only.**
