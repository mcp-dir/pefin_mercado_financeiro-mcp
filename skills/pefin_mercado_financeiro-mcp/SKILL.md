---
name: pefin_mercado_financeiro-mcp
description: Skill da REST API do Indicadores de Crédito no Mercado Financeiro na MCP.AI: 1 endpoint em /api/pefin_mercado_financeiro. Indicadores de crédito de uma pessoa física ou jurídica no mercado financeiro, modelados a partir do sistema de crédito do Banco Central: pendências, limite, score e comprometimento por período (30 a 360 dias), por mês e ano de referência. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Indicadores de Crédito no Mercado Financeiro — REST API skill

Você tem acesso à **Indicadores de Crédito no Mercado Financeiro** REST API na MCP.AI.

> Indicadores de crédito de uma pessoa física ou jurídica no mercado financeiro, modelados a partir do sistema de crédito do Banco Central: pendências, limite, score e comprometimento por período (30 a 360 dias), por mês e ano de referência. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/pefin_mercado_financeiro
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/pefin_mercado_financeiro/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"MESANO":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/pefin_mercado_financeiro/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `pefin_mercado_financeiro_consultar`

Indicadores de crédito de uma pessoa física ou jurídica no mercado financeiro, modelados a partir do sistema de crédito do Banco Central: pendências, limite, score e comprometimento por período (30 a _(POST /api/pefin_mercado_financeiro/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `CNPJ` | string | Não | CNPJ a consultar (só números). Informe CNPJ ou CPF. |
| `CPF` | string | Não | CPF a consultar (só números). Informe CPF ou CNPJ. |
| `MESANO` | string | Sim | Mês e ano de referência no formato MMAAAA (ex.: 062026). |
| `completo` | boolean | Não | Opcional. Por padrão (false) listas longas vêm resumidas aos primeiros itens, com a contagem total preservada. Use true para a resposta COMPLETA na mesma consulta. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_pefin_mercado_financeiro` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
