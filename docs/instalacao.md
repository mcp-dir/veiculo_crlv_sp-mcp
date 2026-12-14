# Instalação detalhada

CRLV-e São Paulo é um servidor MCP remoto. Aponte seu cliente pra `https://api.mcp.ai/p_veiculo_crlv_sp`. Snippets rápidos: [INSTALL.md](../INSTALL.md).

| Cliente | URL | Auth |
|---|---|---|
| Claude Desktop | `https://api.mcp.ai/p_veiculo_crlv_sp` | OAuth 2.1 ou agent-auth |
| Cursor | `https://api.mcp.ai/p_veiculo_crlv_sp` | OAuth 2.1 ou agent-auth |
| VS Code (Copilot) | `https://api.mcp.ai/p_veiculo_crlv_sp` | OAuth 2.1 ou agent-auth |

A config JSON é a mesma em todos: só a URL, sem headers.

## Desinstalar

Remova o bloco `mcpServers.veiculo_crlv_sp` (ou `servers.veiculo_crlv_sp` no VS Code) do config do cliente e reinicie.
