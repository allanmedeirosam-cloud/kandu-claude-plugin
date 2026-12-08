# Plugin do Kandu para o Claude

Conecta o Claude ao Kandu pelo servidor MCP https://kandu.com.br/mcp (OAuth: na primeira vez, o Claude abre a tela do Kandu para você escolher o espaço de trabalho e autorizar).

- Claude Code: `claude plugin install` a partir desta pasta, ou só o conector: `claude mcp add --transport http kandu https://kandu.com.br/mcp` e depois `/mcp`.
- Claude (site, Desktop, celular): Personalizar › Conectores › Adicionar conector personalizado › URL https://kandu.com.br/mcp.
- Sem navegador (servidores, automações): crie um token pessoal no Kandu (Configurações › Integrações) e use o cabeçalho `Authorization: Bearer <token>`.

Ajuda: https://kandu.com.br/ajuda/integracoes/claude-e-chatgpt
