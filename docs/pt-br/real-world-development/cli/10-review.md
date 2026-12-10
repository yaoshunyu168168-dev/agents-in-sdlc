---
title: "Lição 10 - Encerramento e próximos passos"
description: "Resumo do fluxo do Copilot CLI, dos dois pull requests, das personalizações reutilizáveis e dos recursos adicionais."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Você usou o GitHub Copilot CLI em um fluxo contínuo da Tailspin Toys:

- preparou um Codespace, instalou o Copilot CLI e encontrou a issue de filtros;
- adicionou avaliações por estrelas e mesclou o primeiro pull request;
- começou pela issue de filtros, criou um plano no modo Plan, implementou no Autopilot e revisou no modo interativo;
- atualizou as instruções, personalizou a skill `quality-checks` e executou verificações;
- adicionou o servidor Playwright MCP e explorou os filtros no navegador;
- criou e selecionou um agente personalizado de QA;
- revisou a alteração completa e autorizou o Agent Merge;
- explorou comandos slash para contexto, modelos, compartilhamento e delegação na nuvem.

## Entregas

O workshop inclui dois marcos de pull request:

1. **Avaliações por estrelas:** exibir `starRating` e um estado explícito para ausência de avaliação nos cartões.
2. **Filtros e qualidade:** implementar filtros, aplicar instruções, personalizar o relatório da skill, criar o agente de QA e incluir testes.

O workshop possui dois marcos de PR, cada um em uma ramificação criada a partir de `main` atualizado:

1. **Avaliações por estrelas:** exibir a avaliação existente em `starRating` e um estado explícito de ausência de avaliação nos cartões dos jogos.
2. **Fluxo de filtros e qualidade:** implementar filtros, atualizar as instruções e aplicá-las ao recurso, personalizar o relatório de `quality-checks`, criar um perfil de QA e incluir os testes associados.

Da fase de planejamento dos filtros até a abertura do PR, você usou a mesma conversa e ramificação. Essas alterações foram combinadas em um único PR para simplificar o workshop.

## Verificação

Combine testes automatizados, inspeção manual no navegador e exploração via Playwright MCP. Revise o código e as evidências antes de autorizar uma mesclagem.

Você verificou o código de várias formas: testes automatizados, inspeção própria no navegador e exploração pelo Copilot em navegador por meio do MCP. A skill `quality-checks` executou testes unitários, lint e verificações de tipos e registrou os resultados no novo formato. O QA reuniu esses resultados com uma revisão dos requisitos e da cobertura de testes antes do PR.

Os testes adicionados devem fechar lacunas reais; uma execução de QA que não exija novos testes pode estar correta. Revise o código e as evidências antes de autorizar a mesclagem e atualize as evidências afetadas após novas alterações.

## Boas práticas

O contexto e as ferramentas moldam o trabalho do Copilot. Instruções definem padrões, skills descrevem tarefas repetíveis, agentes personalizados definem funções especialistas e servidores MCP conectam ferramentas externas.

Use **Plan** para definir uma abordagem, **Interactive** para manter o controle de alterações específicas e **Autopilot** para tarefas bem definidas.

Selecione o modo e o modelo conforme a tarefa. Use o modo **Plan** para pensar em uma abordagem antes de construir, **Interactive** para acompanhar alterações específicas e **Autopilot** para tarefas com escopo claro. Prefira um modelo mais rápido para edições rotineiras e um modelo mais capaz para trabalhos complexos.

O contexto continua tão importante quanto a infraestrutura. Descrever claramente o que deve ser construído, por que ele é necessário e como deve ser feito muda significativamente o resultado.

## Mais para explorar

Você já cobriu o fluxo principal. Alguns outros recursos do CLI merecem atenção:

- `/review` para pedir ao agente de revisão de código que analise as alterações;
- `/rubber-duck` para discutir um problema e obter outra perspectiva;
- `/fleet` para orquestrar subtarefas independentes em paralelo;
- `/worktree` para isolar uma tarefa separada.
