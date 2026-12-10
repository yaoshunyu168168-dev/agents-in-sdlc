---
title: "Ejercicio 8 - Crea y combina la PR de la función"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas juntos, después crea una PR y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Tu implementación del filtrado, las actualizaciones de las instrucciones, la actualización de la habilidad, el perfil de aseguramiento de calidad (QA) y las pruebas están guardados en una rama. Ahora revisarás todo junto y abrirás una solicitud de incorporación de cambios. Ya combinaste tú mismo la PR de valoraciones con estrellas; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la función, las actualizaciones de instrucciones, la actualización de la habilidad y el agente de QA en varias PR. Para simplificar el taller, hemos mantenido todo el flujo de trabajo de filtrado y calidad en una conversación y una rama, de modo que todo ese trabajo quede incluido en esta PR.

En este ejercicio:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de la combinación.
- inspeccionarás el conjunto completo de cambios y las evidencias de verificación.
- crearás la PR del filtrado.
- habilitarás Agent Merge solo después de la revisión y confirmarás que se haya combinado la PR.

## Introducción a Agent Merge

**Agent Merge** automatiza el trabajo restante necesario para incorporar una solicitud de incorporación de cambios. Cuando lo habilitas, Copilot gestiona lo que impide que avance la PR: corrige comprobaciones fallidas de integración continua (CI), responde a comentarios de revisión y cambia la base cuando hace falta; después, habilita la combinación automática de GitHub cuando el repositorio lo permite.

Hasta ahora has seleccionado tú **Merge pull request**. Agent Merge puede asumir esa responsabilidad. Revisa el trabajo y decide si está listo antes de habilitarlo.

## Usa Agent Merge para gestionar la PR

Con todo el código creado, vamos a revisarlo conjunto, crear la PR y permitir que Agent Merge gestione el resto del proceso.

1. Vuelve a tu Codespace.
2. Abre el diálogo de agentes introduciendo `/agent`.
3. Selecciona **Default** en la lista de opciones y pulsa <kbd>Enter</kbd>.
4. Crea una PR nueva con el comando `/pr create`.
5. Activa Agent Merge mediante `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la PR. Cuando todo finalice correctamente, realizará la combinación.
7. Comprueba que aparezca un mensaje de Copilot similar a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no omite aprobaciones obligatorias, protecciones de rama, colas de combinación, configuración del repositorio ni permisos que falten. Si queda bloqueado, lee el motivo indicado y completa manualmente la combinación revisada cuando tu repositorio lo permita.

## Resumen y pasos siguientes

Has automatizado varias partes del proceso de desarrollo, incluida la generación de código, las pruebas y la validación, así como el proceso de solicitudes de incorporación de cambios. En este ejercicio:

- has aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de la combinación.
- has inspeccionado el conjunto completo de cambios y las evidencias de verificación.
- has creado la PR del filtrado.
- has habilitado Agent Merge solo después de la revisión y confirmado que se combinó la PR.

A continuación, [explorarás otros comandos de barra útiles de Copilot CLI][next-lesson] para contexto, modelos, uso compartido y delegación opcional a la nube.

## Recursos

- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
