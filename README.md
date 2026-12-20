# Leilão de Imóveis Brasil MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-alexgurrao-leilao-de-imoveis-brasil-mcp-2849a140/badge.svg)](https://www.tensorblock.co/mcp/servers/github-alexgurrao-leilao-de-imoveis-brasil-mcp-2849a140)

Servidor MCP remoto e gratuito do [Leilão de Imóveis Brasil](https://leilaodeimoveisbr.com.br/) para buscar imóveis reais em leilão em todo o Brasil, com lance, avaliação, desconto, data de encerramento e link oficial do leiloeiro ou banco. Somente leitura, sem login e sem chave de API.

- **Endpoint:** `https://leilaodeimoveisbr.com.br/mcp` (Streamable HTTP)
- **Registro oficial MCP:** `br.com.leilaodeimoveisbr/leilao-de-imoveis-brasil`
- **Como conectar:** https://leilaodeimoveisbr.com.br/conectar

```json
{
  "mcpServers": {
    "leilao-de-imoveis-brasil": { "type": "streamable-http", "url": "https://leilaodeimoveisbr.com.br/mcp" }
  }
}
```

Claude Code: `claude mcp add --transport http leilao-de-imoveis-brasil https://leilaodeimoveisbr.com.br/mcp`

Ferramentas: buscar imóveis por cidade/tipo/orçamento, ver detalhes de um imóvel, oportunidades com maior desconto, guias de leilão e dados datados do mercado (5 ferramentas).

Transparência: este servidor só busca e informa; não vende imóveis nem dá lances. A arrematação acontece no site oficial do leiloeiro ou banco. Leia o edital completo antes de qualquer lance.

Licença MIT para os arquivos deste repositório.
