# Autenticação

Indicadores de Crédito no Mercado Financeiro usa um único endpoint público (`https://api.mcp.ai/p_pefin_mercado_financeiro`).

Dois fluxos, escolhidos automaticamente pelo cliente:

- **OAuth 2.1** (recomendado, cliente moderno) — browser abre na 1ª chamada, login via magic-link, token rotaciona sozinho, nunca passa pelo chat.
- **agent-auth** (cliente sem OAuth) — o agente expõe a tool `authenticate(token)`. Você abre `https://app.mcp.ai/agent-auth`, faz login, copia o JWT e cola no chat. ⚠️ o JWT passa pelo provedor LLM — rotacione periodicamente.

Config do cliente nos dois casos:
```json
{ "mcpServers": { "pefin_mercado_financeiro": { "url": "https://api.mcp.ai/p_pefin_mercado_financeiro" } } }
```
