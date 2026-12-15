<div align="center">

# AI Pier

**Open Multi-Device Agent Substrate & Pluggable Runtime Ecosystem**

*Standardized contracts, cross-device `@session` context handoff, and embeddable primitives — adopt the showcase or build your own Agent platform.*

</div>

---

## Repositories · 仓库矩阵

| Repository | npm Scope | Description |
| --- | --- | --- |
| [**ai-pier/pier**](https://github.com/ai-pier/pier) | `@ai-pier/cli`, `core`, `sdk`, `hub`, `react`, `vue` | Open multi-device Agent substrate — `@mention` sessions across Mac & Linux devboxes, HTTP/SSE, SDK, MCP, React/Vue UI, isolated single-session sharing, and built-in showcase · 开放的多设备 Agent 能力底座与样板间 |
| [**ai-pier/runtime-extensions**](https://github.com/ai-pier/runtime-extensions) | `@ai-pier/runtime-*` | Pluggable native runtime adapters (`RuntimeExtension` v1) for Codex CLI, Claude Code, Agy CLI, and Agy App · 可插拔原生 Agent 运行时适配器集合 |

## Design Principles · 设计原则

- **Open Substrate First**: Every capability is exposed via clean HTTP/SSE, SDK, CLI, and MCP contracts — never locked to a single frontend.
- **Origin Ownership**: Native runtimes keep authoritative ownership of histories, write locks, models, and approvals.
- **Composable Boundaries**: New capabilities (session substrate, runtimes, gateways, tools) evolve with independent contracts under the `@ai-pier` scope.
