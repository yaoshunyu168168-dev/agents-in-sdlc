---
title: "Lição 12 - Implantação do site com GitHub Pages"
description: "Use o aplicativo GitHub Copilot para configurar um fluxo de trabalho do Pages, revisar o pull request e verificar o Space Quiz publicado."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Publique o Space Quiz com GitHub Pages. O Copilot pode preparar o fluxo de implantação, mas você continua responsável por revisar as alterações e confirmar que o site está ativo.

Neste exercício, você vai:

- pedir ao Copilot que configure uma implantação no GitHub Pages;
- revisar o fluxo de trabalho e o pull request;
- acompanhar a implantação e verificar o site publicado.

## Cenário

O Space Quiz já está em um repositório do GitHub, mas precisa de uma forma simples de ser acessado. Publicar o site com GitHub Pages torna-o disponível por meio de uma URL pública sem adicionar um servidor ou dependência de tempo de execução.

## Peça ao Copilot que prepare a implantação

> [!WARNING]
> Criar um pull request pode confirmar e enviar código. Revise suas configurações de aprovação e o repositório de destino antes de enviar o prompt abaixo.

Na sessão do aplicativo Copilot para `space-quiz`, envie:

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## Revise o fluxo de trabalho e o pull request

1. Confirme que o README seja criado somente se o repositório ainda não tiver um.
2. Revise as alterações do pull request, incluindo as etapas de build e implantação, os gatilhos e as permissões.
3. Confirme que o fluxo de trabalho seja implantado a partir da ramificação padrão.
4. Solicite correções e revise o diff atualizado. Aguarde as verificações obrigatórias antes de autorizar a mesclagem.

## Autorize a mesclagem e a implantação

> [!WARNING]
> O prompt a seguir autoriza o agente a mesclar o pull request, alterar as configurações do Pages e publicar o site. Envie-o somente após revisar completamente o repositório e o pull request.

Substitua `<PR_NUMBER>` pelo número do pull request revisado:

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![Diagrama de três etapas: pull request do space-quiz mesclado; execução bem-sucedida da ação Deploy website; e o Space Quiz publicado em seu nome no GitHub Pages.](../../../_images/first-steps-app-pages-deploy.svg)

## Verifique a implantação

1. Acompanhe a execução do GitHub Actions até que ela seja concluída com sucesso.
2. Abra a URL informada e confirme que o Space Quiz é carregado.

Se o agente não puder habilitar o Pages ou mesclar o pull request, siga as instruções específicas que ele fornecer. Não considere a tarefa concluída até a implantação funcionar e o site ficar disponível.

## Resumo e próximos passos

Seu Space Quiz agora está disponível como um site ativo. Continue para a [Lição 13: Revisão e próximos passos][next-lesson].

[next-lesson]: ../13-review/
