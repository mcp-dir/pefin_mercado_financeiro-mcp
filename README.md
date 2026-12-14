# Indicadores de Crédito no Mercado Financeiro

### Indicadores de Crédito no Mercado Financeiro para Claude, ChatGPT e agentes de IA

Indicadores de crédito de uma pessoa física ou jurídica no mercado financeiro, modelados a partir do sistema de crédito do Banco Central: pendências, limite, score e comprometimento por período (30 a 360 dias), por mês e ano de referência. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

- 📊 **1 ferramenta**
- 🔒 **Somente leitura**
- 💬 **Funciona com qualquer cliente MCP**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Login via magic-link (sem senha)**

[English version](README.en.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `Indicadores de Crédito no Mercado Financeiro` e **URL** `https://api.mcp.ai/p_pefin_mercado_financeiro`.

### Cursor

[➕ Instalar Indicadores de Crédito no Mercado Financeiro no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=pefin_mercado_financeiro&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9wZWZpbl9tZXJjYWRvX2ZpbmFuY2Vpcm8ifQ==)

### VS Code (Copilot Chat)

[➕ Instalar Indicadores de Crédito no Mercado Financeiro no VS Code](vscode:mcp/install?name=pefin_mercado_financeiro&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_pefin_mercado_financeiro%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_pefin_mercado_financeiro
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Indicadores de crédito do CNPJ 12345678000190 em 06/2026
Score e comprometimento financeiro do CPF 12345678909
```

---

## 1 ferramenta disponível

| Tool | Descrição |
|---|---|
| `pefin_mercado_financeiro_consultar` | Indicadores de crédito de uma pessoa física ou jurídica no mercado financeiro, modelados a partir do sistema de crédito do Banco Central: pendências, limite, score e comprometimento por período (30 a 360 dias), por mê… |

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Pré-pago (carteira de créditos), paga por uso. Veja [docs/precos.md](docs/precos.md).

---

## Privacidade & LGPD

- **Somente leitura**, nenhuma ferramenta altera dados na origem.
- **Sub-processadores**: o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**O servidor é open source?**
O servidor é proprietário (hosted). Este repositório é o wrapper público com manifestos, docs e skills — tudo MIT.

**Posso usar com agente próprio (não Claude/Cursor)?**
Sim — qualquer cliente que suporte MCP over HTTP. URL: `https://api.mcp.ai/p_pefin_mercado_financeiro`.


---

## Suporte

- 📧 [pefin_mercado_financeiro@mcp.ai](mailto:pefin_mercado_financeiro@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/pefin_mercado_financeiro-mcp/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_pefin_mercado_financeiro` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
