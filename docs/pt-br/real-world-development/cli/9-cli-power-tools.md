---
title: "Lição 9 - Comandos slash no GitHub Copilot CLI"
description: "Explore comandos slash para contexto, modelos, compartilhamento e delegação opcional na nuvem."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

O GitHub Copilot CLI oferece muitos comandos slash para configuração e diagnóstico.

Nesta lição, você vai usar:

- `/context` e `/compact` para gerenciar o contexto;
- `/model` para selecionar um modelo;
- `/share` para exportar ou compartilhar uma sessão;
- comandos opcionais para trabalho paralelo, worktrees e delegação ao agente de nuvem.

## Cenário

Você concluiu o fluxo principal do CLI. Agora veremos outras capacidades: gerenciamento de contexto, troca de modelos, compartilhamento de sessões e delegação opcional ao [agente de nuvem do Copilot][about-cloud-agent].

## Explore o contexto

1. Execute `/context` e observe o modelo, o uso de tokens e a divisão do contexto.
2. Execute `/compact`.
3. Execute `/context` novamente e compare os resultados.

Use `/clear` ou `/new` ao começar uma tarefa não relacionada.

## Escolha o modelo

Execute `/model`, explore os modelos disponíveis e mantenha o atual ou selecione outro.

## Compartilhe uma sessão

Execute `/help` e revise as opções de `/share`. Você pode exportar para um arquivo Markdown ou HTML, criar um link compartilhável ou publicar um gist.

Revise o conteúdo exportado antes de enviá-lo. A exportação pode incluir prompts, respostas e detalhes do projeto.

Publicar um link ou gist é opcional. Não publique conteúdo do repositório ou da conversa que sua equipe não pretenda compartilhar.

O comando `/share` pode exportar para um arquivo Markdown ou HTML, criar um link compartilhável ou publicar um GitHub gist. Para um export local, use `/share file`.

## Escalone ou delegue

Comandos opcionais:

- `/fleet` divide subtarefas independentes entre subagentes;
- `/worktree` cria uma worktree isolada;
- `/delegate` envia uma tarefa ao agente de nuvem do Copilot.

Antes de usar esses comandos, comece uma tarefa bem definida e revise o resultado pelo fluxo normal.

## Resumo e próximos passos

Os comandos slash permitem configurar o Copilot CLI, compartilhar sessões e consultar informações do funcionamento da ferramenta.

Nesta lição, você:

- usou `/context` e `/compact` para gerenciar o contexto;
- usou `/model` para selecionar um modelo;
- aprendeu como `/share` pode exportar ou compartilhar uma sessão;
- explorou opções para trabalho paralelo, worktrees e delegação na nuvem.

O workshop principal está concluído. Para aprofundar o trabalho assíncrono com agentes, continue no [workshop do agente de nuvem][cloud-workshop].

[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
