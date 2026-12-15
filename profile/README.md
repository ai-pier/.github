<div align="center">

# AI Pier

**Composable AI Infrastructure & Open Agent Capabilities**

*Standardized contracts, multi-device federation, and embeddable primitives — adopt the showcase or build your own Agent platform.*

</div>

---

## Repositories · 仓库矩阵

| Repository | npm Scope | Description |
| --- | --- | --- |
| [**ai-pier/dialogue**](https://github.com/ai-pier/dialogue) | `@ai-pier/dialogue*` | Open multi-device Agent command & orchestration substrate (HTTP/SSE, SDK, MCP, single-session sharing, React/Vue UI, and built-in showcase) · 开放的多设备 Agent 指挥作战底座与能力样板间 |
| [**ai-pier/runtime-extensions**](https://github.com/ai-pier/runtime-extensions) | `@ai-pier/runtime-*` | Pluggable native runtime adapters (`RuntimeExtension` v1) for Codex CLI, Claude Code, Agy CLI, and Agy App · 可插拔原生 Agent 运行时适配器集合 |

## Design Principles · 设计原则

- **Open Substrate First**: Every capability is exposed via clean HTTP/SSE, SDK, CLI, and MCP contracts — never locked to a single frontend.
- **Origin Ownership**: Native runtimes keep authoritative ownership of histories, write locks, models, and approvals.
- **Composable Boundaries**: New capabilities (dialogue, runtimes, memory, tools) evolve with independent contracts under the `@ai-pier` scope.
