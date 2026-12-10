---
title: "Lição 6 - Validar funcionalidades com o Playwright MCP"
description: "Inspecione ou configure o Playwright MCP no Copilot CLI e use-o para explorar os filtros em um navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Escrever código é apenas uma parte do trabalho. Também precisamos lidar com dados, serviços externos e oferecer novas automações ao Copilot. É aí que entram os servidores MCP. O MCP (Model Context Protocol) permite que o Copilot vá além das funcionalidades integradas ao CLI e acesse ferramentas e serviços adicionais.

Nesta lição, você vai:

- entender o MCP e como o Copilot CLI o usa;
- adicionar o servidor MCP do Playwright;
- pedir ao agente que controle um navegador.

## Cenário

Testes unitários e testes ponta a ponta são importantes, mas validar alterações na interface exige interagir com ela. Você quer permitir que o Copilot use o site como um usuário para automatizar a validação e aumentar a confiança nas atualizações.

## O que é Model Context Protocol (MCP)?

O [Model Context Protocol (MCP)][mcp-blog-post] permite que agentes de IA se comuniquem com ferramentas externas e serviços. Por meio do MCP, eles podem acessar informações atualizadas e executar ações em seu nome.

Essas ferramentas e recursos são acessados por um servidor MCP, que funciona como ponte entre o agente e os serviços externos.

Alguns servidores populares são:

- **[Servidor MCP do GitHub][github-mcp]**: fornece acesso às APIs para gerenciar repositórios, issues e pull requests;
- **[Servidor MCP do Playwright][playwright-mcp-server]**: fornece recursos de automação de navegador com Playwright.

O GitHub mantém um [registro de MCP][mcp-registry] para facilitar a descoberta e as contribuições ao ecossistema.

> [!CAUTION]
> Trate servidores MCP como qualquer outra dependência do projeto. Antes de usar um, revise o código-fonte, confirme o editor e considere as implicações de segurança.

## Configure o Playwright MCP

Se o servidor já estiver configurado, pule esta etapa.

1. No Copilot CLI, execute `/mcp add`.
2. Use `playwright` como nome.
3. Selecione o tipo **STDIO**.
4. Informe o seguinte comando:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

5. Salve com <kbd>Control</kbd>+<kbd>S</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux).

> [!CAUTION]
> Trate servidores MCP como outras dependências: revise o código-fonte, confirme o editor e considere os riscos de segurança.

## Peça ao Copilot que explore o recurso pelo Playwright

Até agora, você confirmou manualmente que a funcionalidade se comporta como esperado. Agora use o servidor MCP do Playwright disponível no Copilot para fazer a mesma verificação.

Use o prompt:

```plaintext
Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
```

2. O Copilot iniciará o servidor, usará o Playwright para interagir com o site, interromperá o servidor e fornecerá um relatório.
3. Leia o relatório e confirme se cada funcionalidade se comporta como esperado.

> [!NOTE]
> Você não precisa dizer ao Copilot qual servidor MCP usar, pois ele normalmente o identifica sozinho. Mesmo assim, indicar o Playwright ajuda a obter resultados mais consistentes.

## Resumo e próximos passos

Você usou o servidor MCP do Playwright para explorar o recurso em um navegador real pelo Copilot CLI:

- aprendeu o que é MCP e como o Copilot CLI o usa;
- adicionou o servidor MCP do Playwright;
- pediu ao agente que conduzisse um navegador e explorasse o recurso de filtros.

Em seguida, você [criará um agente personalizado de QA][next-lesson] que reúne a skill e as ferramentas de navegador em uma função especializada.

## Recursos

- [O que é MCP?][mcp-blog-post]
- [Servidor Playwright MCP da Microsoft][playwright-mcp-server]
- [Adicionar servidores MCP ao Copilot CLI][add-mcp]

[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
