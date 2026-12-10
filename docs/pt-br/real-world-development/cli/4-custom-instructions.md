---
title: "Lição 4 - Orientando o Copilot com instruções personalizadas"
description: "Explore instruções do repositório, adicione um padrão de documentação e aplique-o ao código dos filtros."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa precisa ser realizada de uma maneira específica, essa orientação deve estar disponível ao Copilot. Os [arquivos de instruções][instruction-files] descrevem não apenas o que você deseja implementar, mas como o código deve ser estruturado. Agora que você criou os filtros, explorará as instruções usadas pelo Copilot, adicionará um padrão de documentação e o aplicará ao código.

Nesta lição, você vai:

- explorar como as instruções do repositório e os arquivos por caminho chegam ao agente;
- atualizar o arquivo de instruções;
- observar o impacto das instruções no código.

## Cenário

Como em toda boa empresa de desenvolvimento, a Tailspin Toys tem diretrizes e requisitos para suas práticas de desenvolvimento. Eles incluem:

- os comentários devem explicar intenção e decisões não óbvias, em vez de repetir o código;
- funções exportadas em `db/` e `src/lib/` devem documentar finalidade, parâmetros e valores de retorno com TSDoc/JSDoc, incluindo um argumento `db` injetável quando houver;
- componentes Astro reutilizáveis devem documentar seus contratos de `Props`, e os comentários devem permanecer atualizados quando o código relacionado mudar;
- as orientações existentes de formatação e lint devem ser preservadas.

Por meio dos arquivos de instruções, você garantirá que o Copilot tenha as informações necessárias para realizar as tarefas alinhadas às práticas destacadas.

## Arquivos de instruções

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot, de modo que ele compreenda melhor seu estilo de programação e seus requisitos. Essa funcionalidade ajuda a obter sugestões e trechos de código mais relevantes. Você pode especificar convenções de programação, bibliotecas e tipos de comentários preferidos. É possível criar instruções para todo o repositório ou para tipos específicos de arquivos.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, um único arquivo enviado ao Copilot em todas as solicitações feitas ao repositório. Ele deve conter informações gerais relevantes para a maioria das solicitações.
- `.github/instructions/*.instructions.md`, que fornece orientações para linguagens, tipos de arquivo ou tarefas específicas.

> [!NOTE]
> Outros formatos e níveis de suporte a instruções variam conforme o ambiente. Consulte a [referência de suporte a instruções personalizadas][custom-instructions-support] antes de depender de um formato específico.

## Explore os arquivos de instruções personalizados deste projeto

Para começar, o projeto inicial já inclui um conjunto de arquivos de instruções. Vamos explorar o que existe antes de fazer uma alteração.

1. No Codespace, abra `.github/copilot-instructions.md`.
2. Explore o arquivo, observando a descrição breve do projeto e as orientações de programação. Essas instruções são aplicadas a todas as interações com o Copilot neste repositório.
3. Abra a pasta `.github/instructions` e explore os arquivos. Observe que existem instruções para Astro, a camada de dados Drizzle, testes e outros assuntos.
4. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` no início, que define quais arquivos serão afetados pelas instruções.
5. Abra `.github/instructions/drizzle.instructions.md` e observe os links para outros arquivos de instruções e arquivos existentes no projeto. Isso permite dividir conjuntos maiores em arquivos reutilizáveis menores e indicar ao Copilot exemplos a seguir.

## Atualize os arquivos de instruções de acordo com a orientação da equipe

Em `.github/copilot-instructions.md`, localize a seção **Code formatting guidance** e adicione o último item:

```markdown
- All new TypeScript should contain TSDocs comments for documentation purposes.
```

O arquivo será salvo automaticamente.

## Use as novas orientações

O Copilot CLI carrega as instruções do repositório quando uma conversa começa. Depois de salvar as instruções atualizadas, saia e retome a conversa dos filtros para que o Copilot comece com a nova orientação sem perder o contexto do recurso.

1. Se a conversa dos filtros ainda estiver aberta, digite `/exit`. O Copilot CLI salva conversas automaticamente.
2. Na raiz do repositório e na ramificação `game-filters-cli`, retome a conversa salva:

   ```bash
   copilot --resume
   ```

Se solicitado, selecione a conversa dos filtros e confirme que a ramificação `game-filters-cli` está ativa.
3. Peça ao Copilot que aplique a orientação atualizada:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. Digite `/diff` e leia os arquivos TypeScript alterados. Observe os novos comentários TSDoc e confirme que eles explicam o código com precisão.

## Resumo e próximos passos

Você explorou como o Copilot CLI recebe contexto dos arquivos de instruções e aplicou um novo padrão ao recurso:

- explorou como instruções do repositório e arquivos de instruções por caminho chegam ao agente;
- atualizou o arquivo de instruções para garantir o cumprimento dos padrões de programação;
- observou o impacto dos arquivos de instruções no código.

Em seguida, você [personalizará e executará a skill reutilizável quality-checks][next-lesson] para garantir que lint e testes sejam executados de maneira consistente.

## Recursos

- [Adicionar instruções personalizadas ao Copilot CLI][instruction-files]
- [Suporte a instruções personalizadas][custom-instructions-support]
- [Melhores práticas para criar instruções personalizadas][instructions-best-practices]
- [Awesome Copilot — coleção de arquivos de instruções e outros recursos][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[awesome-copilot]: https://github.com/github/awesome-copilot
[next-lesson]: ../5-agent-skills/
