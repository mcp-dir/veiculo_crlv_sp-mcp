# CRLV-e São Paulo

### CRLV-e São Paulo para Claude, ChatGPT e agentes de IA

Consulta o licenciamento (CRLV-e) de um veículo registrado em São Paulo a partir da placa, com RENAVAM, chassi, ano, combustível, cor e município. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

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

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `CRLV-e São Paulo` e **URL** `https://api.mcp.ai/p_veiculo_crlv_sp`.

### Cursor

[➕ Instalar CRLV-e São Paulo no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=veiculo_crlv_sp&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF92ZWljdWxvX2NybHZfc3AifQ==)

### VS Code (Copilot Chat)

[➕ Instalar CRLV-e São Paulo no VS Code](vscode:mcp/install?name=veiculo_crlv_sp&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_veiculo_crlv_sp%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_veiculo_crlv_sp
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
CRLV-e da placa ABC1D23 em São Paulo
O licenciamento da placa ABC1D23 (SP) está em dia?
```

---

## 1 ferramenta disponível

| Tool | Descrição |
|---|---|
| `veiculo_crlv_sp_consultar` | Consulta o licenciamento (CRLV-e) de um veículo registrado em São Paulo a partir da placa, com RENAVAM, chassi, ano, combustível, cor e município. |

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
Sim — qualquer cliente que suporte MCP over HTTP. URL: `https://api.mcp.ai/p_veiculo_crlv_sp`.


---

## Suporte

- 📧 [veiculo_crlv_sp@mcp.ai](mailto:veiculo_crlv_sp@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/veiculo_crlv_sp-mcp/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_veiculo_crlv_sp` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
