---
title: "Lição 3 - Modos do agente: Plan e Autopilot"
description: "Use o modo Plan para concordar com uma abordagem, o Autopilot para criar os filtros a partir de uma issue e o modo interativo para revisar o resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Começamos adicionando um recurso pequeno ao projeto, mas alterações maiores exigem um processo mais robusto. Felizmente, o GitHub Copilot CLI foi desenvolvido para se integrar ao fluxo existente da organização e garantir que construamos as coisas certas da maneira certa. Esta é a primeira de várias lições que seguirão um processo típico de desenvolvimento orientado por agentes: você começará por uma issue, usará o modo Plan e implementará o recurso no modo Autopilot.

> [!NOTE]
> Você usará a mesma conversa e ramificação durante todo o fluxo do recurso. Normalmente, haveria ramificações ou PRs diferentes para diferentes tipos de arquivos, mas aqui usamos um atalho para nos concentrarmos nos conceitos principais.

Neste exercício, você vai:

- iniciar uma nova conversa do Copilot a partir de uma issue do GitHub;
- definir os requisitos no modo Plan;
- implementar a funcionalidade no modo Autopilot;
- revisar o código;
- validar a funcionalidade em um navegador encaminhado.

À medida que continuar este recurso, você atualizará as instruções do repositório, personalizará a skill existente `quality-checks`, adicionará a validação MCP, criará um agente de QA e abrirá o PR do recurso.

## Cenário

O catálogo da Tailspin Toys está crescendo e os visitantes precisam filtrar jogos por categoria e editora. A issue do backlog descreve o recurso, mas decisões como combinar filtros precisam ser acordadas antes da implementação. Você usará o modo Plan para resolver essas decisões e depois autorizará uma implementação limitada no modo Autopilot.

## Contexto

A introdução de agentes de programação por IA ao seu fluxo não altera os fundamentos. Pelo contrário, eles se tornam ainda mais importantes. A maioria dos desenvolvedores segue um fluxo semelhante a:

1. Começar por uma issue registrada que descreva o trabalho.
2. Criar um plano do que precisa ser construído.
3. Construir e revisar o código.
4. Executar testes para validar o código.
5. Validar manualmente a nova funcionalidade.
6. Criar um pull request (PR).
7. Depois que o código for revisado e a integração contínua passar, mesclar o código.

> [!NOTE]
> Os detalhes exatos variam conforme a equipe e a organização, mas a maioria segue uma variação do fluxo acima.

Ao seguir essa abordagem padrão, você garante que o código gerado por IA atenda aos requisitos e passe pelo mesmo processo de análise do código escrito manualmente.

## Modos de conversa

O **modo de conversa** controla a autonomia do agente. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar entre os modos:

- **Interactive**: você e o agente trabalham juntos. O agente sugere alterações e aguarda sua entrada antes de continuar.
- **Plan**: o agente cria primeiro um plano e fica impedido de editar arquivos do projeto.
- **Autopilot**: o agente trabalha de forma autônoma, escreve código, executa testes e itera até concluir a tarefa.

Comece no modo Plan, revise o plano e use o Autopilot para implementá-lo.

## Comece pela issue

Antes de iniciar o trabalho de filtros, retorne ao Codespace e confirme que o repositório e o terminal estão prontos.

1. Retorne ao Codespace. Se ele estiver parado, reinicie-o antes de continuar.
2. Confirme que o PR de avaliações por estrelas foi mesclado.
3. Se o terminal não estiver aberto, pressione <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Atualize `main` e crie uma ramificação para o trabalho dos filtros:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicie o Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pressione <kbd>Tab</kbd> duas vezes para abrir a aba **Issues**.
7. Pressione <kbd>A</kbd> para mostrar todas as issues.
8. Use as teclas de direção para destacar a issue chamada **Allow users to filter games by category and publisher**.
9. Pressione <kbd>C</kbd> para adicionar a issue ao prompt e retornar à aba **Session**.

Observe que o prompt agora começa com `#7` (ou outro número semelhante). O `#` permite incluir uma issue ou pull request (PR) do GitHub no contexto.

## Planeje a funcionalidade

Planejar permite definir a abordagem antes de entregar o trabalho ao Copilot. É uma boa prática reservar algum tempo para planejar tarefas complexas.

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar no modo Plan. Confirme que o indicador abaixo do prompt mostra **Plan**.
2. Depois da referência à issue adicionada na etapa anterior, digite:

   ```plaintext
   Create a plan for implementing this feature.
   ```

O Copilot começará a construir o plano explorando o projeto e determinando a melhor abordagem.

3. Ao longo do processo, o Copilot poderá fazer perguntas sobre o funcionamento dos filtros. Responda com base em suas decisões. Não há respostas erradas aqui.
4. Depois de concluir o plano, pressione <kbd>Control</kbd>+<kbd>E</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandi-lo.
5. Role para cima e para baixo e revise o plano.
6. Peça ao Copilot que revise qualquer parte que não corresponda às suas decisões.

## Aprove o Autopilot

Com o plano escrito e revisado, é hora de implementá-lo. Use o Autopilot para permitir que o Copilot conclua o trabalho.

O Autopilot permite que o Copilot itere sobre o problema até considerar a tarefa concluída.

1. Selecione **Accept plan and build on autopilot (recommended)** ou a opção com nome semelhante nesta versão.
2. Confirme que o indicador abaixo do prompt mostra **Autopilot**.
3. Observe o Copilot iterar sobre o plano, gerar código e executar testes.

> [!NOTE]
> A aprovação pode iniciar a implementação imediatamente, por isso revise o plano antes. Se o Copilot informar dependências ausentes ou conflito de porta, resolva o problema de configuração antes de considerar as verificações concluídas.

## Revise e valide a implementação

Depois que o código é gerado, ele deve ser revisado antes da mesclagem, assim como qualquer outro código.

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar no modo Interactive. Confirme que o indicador não mostra mais **Plan** nem **Autopilot**.
2. Digite `/diff` e inspecione a implementação dos filtros e os testes.
3. Compare o resultado com a issue e as decisões tomadas durante o planejamento.
4. Depois de revisar o código, pressione <kbd>Esc</kbd> para sair da visualização do diff.
5. Revise a saída das verificações do projeto e peça ao Copilot que resolva qualquer falha.

## Explore o novo recurso

O código parece correto, mas ele funciona? Vamos iniciar o aplicativo como antes e abrir o site pela porta encaminhada do Codespaces.

1. Peça ao Copilot que inicie o aplicativo:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Quando o Codespaces informar que a porta `4321` está disponível, selecione **Open in Browser**.
3. Teste o filtro por categoria, o filtro por editora e as combinações acordadas no plano.
4. Confirme que o comportamento de redefinição e de resultados vazios corresponde à issue e às suas decisões.
5. Retorne ao Codespace e peça ao Copilot que interrompa o servidor de desenvolvimento iniciado.

## Resumo e próximos passos

Você usou diferentes modos de conversa para criar e revisar um recurso. Nesta lição, você:

- iniciou uma nova conversa do Copilot a partir de uma issue do GitHub;
- definiu requisitos no modo Plan;
- implementou o novo recurso no modo Autopilot;
- revisou o código;
- validou manualmente o recurso em um navegador encaminhado.

Em seguida, vamos aprofundar a geração de código e garantir que ela siga práticas documentadas, usando [instruções personalizadas][next-lesson].

## Recursos

- [Autopilot no GitHub Copilot CLI][autopilot]
- [Referência de comandos do Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
