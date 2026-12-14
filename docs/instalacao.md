# Instalação detalhada

Indicadores de Crédito no Mercado Financeiro é um servidor MCP remoto. Aponte seu cliente pra `https://api.mcp.ai/p_pefin_mercado_financeiro`. Snippets rápidos: [INSTALL.md](../INSTALL.md).

| Cliente | URL | Auth |
|---|---|---|
| Claude Desktop | `https://api.mcp.ai/p_pefin_mercado_financeiro` | OAuth 2.1 ou agent-auth |
| Cursor | `https://api.mcp.ai/p_pefin_mercado_financeiro` | OAuth 2.1 ou agent-auth |
| VS Code (Copilot) | `https://api.mcp.ai/p_pefin_mercado_financeiro` | OAuth 2.1 ou agent-auth |

A config JSON é a mesma em todos: só a URL, sem headers.

## Desinstalar

Remova o bloco `mcpServers.pefin_mercado_financeiro` (ou `servers.pefin_mercado_financeiro` no VS Code) do config do cliente e reinicie.
