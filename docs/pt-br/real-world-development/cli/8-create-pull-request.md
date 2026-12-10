---
title: "Lição 8 - Criar e mesclar o pull request da funcionalidade"
description: "Revise a implementação, as instruções, a skill, o agente de QA e os testes; depois crie o PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Agora é hora de revisar todo o trabalho da funcionalidade e abrir um pull request. Depois da revisão, você poderá usar o **Agent Merge** para automatizar o ciclo de integração.

> [!NOTE]
> Normalmente, recurso, atualizações de instruções, skill e agente de QA seriam divididos em alguns PRs separados. Para simplificar o workshop, eles permanecem em uma conversa e ramificação comuns e serão enviados a um único PR.

Nesta lição, você vai:

- aprender o que é Agent Merge e como ele automatiza o ciclo de merge;
- analisar a alteração completa e as evidências de verificação;
- criar o PR dos filtros;
- habilitar o Agent Merge somente depois da revisão e confirmar a mesclagem.

## Cenário

Durante o fluxo dos filtros, você usou o Copilot para planejar, implementar e verificar uma funcionalidade. Agora a Tailspin Toys quer automatizar o restante do trabalho do PR mantendo a autorização da mesclagem sob controle do desenvolvedor.

## Apresentação do Agent Merge

O **Agent Merge** automatiza o trabalho restante necessário para integrar um pull request. Ao ativá-lo, o Copilot resolve bloqueios do PR, como falhas de integração contínua, comentários de revisão e necessidade de rebase. Em seguida, habilita o merge automático quando as configurações do repositório permitirem.

Até aqui, você selecionou **Merge pull request** manualmente. O Agent Merge pode assumir essa responsabilidade depois que você revisar o trabalho e decidir que ele está pronto.

## Crie o pull request

1. Retorne ao Codespace.
2. Execute `/agent` e selecione **Default**.
3. Execute `/pr create`.
4. Revise o diff completo e todas as evidências de verificação.
5. Ative o Agent Merge com `/pr agentmerge`.

O Agent Merge pode corrigir falhas de CI, responder a comentários de revisão e realizar rebase quando necessário. Quando os requisitos forem atendidos, ele habilitará o merge automático.

> [!IMPORTANT]
> O Agent Merge não ignora aprovações obrigatórias, proteções de ramificação, filas de merge, configurações do repositório ou permissões ausentes. Se estiver bloqueado, siga o motivo informado e conclua manualmente a mesclagem autorizada.

## Resumo e próximos passos

Você revisou o conjunto completo de alterações, criou o PR e confirmou a mesclagem assistida pelo Agent Merge.

Nesta lição, você:

- aprendeu o que é Agent Merge e como ele automatiza o ciclo de merge;
- analisou a alteração completa e as evidências de verificação;
- criou o PR dos filtros;
- habilitou o Agent Merge somente depois da revisão e confirmou a mesclagem.

Em seguida, você [explorará outros comandos slash úteis do Copilot CLI][next-lesson] para contexto, modelos, compartilhamento e delegação opcional na nuvem.

## Recursos

- [Gerenciar pull requests com o Copilot CLI][manage-prs]
- [Referência de comandos do Copilot CLI][cli-reference]

[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[next-lesson]: ../9-cli-power-tools/
