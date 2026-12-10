---
title: "Ejercicio 10 - Conclusión y siguientes pasos"
description: "Recapitula el flujo de trabajo de Copilot CLI, las dos solicitudes de incorporación de cambios, las personalizaciones reutilizables y otros recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado GitHub Copilot CLI a lo largo de un flujo continuo con Tailspin Toys. En este taller:

- has preparado un Codespace, instalado Copilot CLI, explorado el proyecto y encontrado la incidencia de filtrado sembrada.
- has añadido valoraciones con estrellas, revisado el resultado en un navegador reenviado y combinado manualmente tu primera solicitud de incorporación de cambios (PR).
- has empezado desde la incidencia de filtrado, definido el enfoque en el modo Plan, construido la función en el modo Autopilot y revisado el resultado en el modo Interactive.
- has orientado al agente mediante instrucciones personalizadas y, después, personalizado la habilidad existente `quality-checks` y usado sus comprobaciones unitarias, lint y comprobaciones de tipos.
- has añadido el servidor Model Context Protocol (MCP) de Playwright y lo has usado para explorar el filtrado en un navegador real.
- has creado y seleccionado un agente personalizado de aseguramiento de calidad (QA) para evaluar requisitos, cobertura, resultados de la habilidad y evidencias del navegador.
- has revisado el cambio completo de filtrado y autorizado Agent Merge para la PR.
- has explorado comandos de barra para el contexto, los modelos, el uso compartido y la delegación opcional a la nube.

## Qué has entregado

El taller contiene dos hitos de PR, cada uno en su propia rama creada desde `main` actualizado:

1. **Valoraciones con estrellas:** muestra la `starRating` existente y un estado explícito de «sin valorar» en las tarjetas de juego.
2. **Flujo de filtrado y calidad:** implementa el filtrado, actualiza las instrucciones y aplícalas a la función, personaliza el informe de `quality-checks`, crea un perfil de QA e incluye las pruebas asociadas.

Desde la planificación del filtrado hasta la apertura de su PR, has utilizado la misma conversación y rama. Hemos combinado todo ese trabajo en una PR para simplificar el taller.

## Distintos tipos de verificación

Has comprobado el código de varias formas: pruebas automatizadas, inspección propia en el navegador y exploración del navegador realizada por Copilot mediante MCP. La habilidad `quality-checks` ejecutó pruebas unitarias, lint y comprobaciones de tipos, y presentó los resultados con el formato nuevo. QA reunió esos resultados con una revisión de los requisitos y la cobertura de pruebas antes de la PR.

Las pruebas añadidas deben cerrar lagunas reales; una ejecución de QA que no necesite nuevas pruebas puede ser correcta. Revisa el código y las evidencias antes de autorizar la combinación y actualiza las evidencias afectadas después de realizar cambios.

## Buenas prácticas

El contexto y las herramientas que proporcionas a Copilot condicionan su trabajo. En este taller, has actualizado instrucciones, personalizado una habilidad, creado un perfil de QA y configurado un servidor MCP. Reutiliza estas personalizaciones entre conversaciones y ajústalas a medida que cambien las necesidades de tu equipo. Las instrucciones establecen estándares, las habilidades describen tareas repetibles, los agentes personalizados definen roles especializados y los servidores MCP conectan herramientas externas. Revisa los cambios reales y los resultados de las herramientas, no solo el resumen del agente.

Adapta el **modo y el modelo** a la tarea. Usa **Plan** para reflexionar sobre un enfoque antes de construir, **Interactive** para mantenerte involucrado en cambios centrados y **Autopilot** para tareas bien acotadas. Elige un modelo más rápido para cambios rutinarios y un modelo más capaz para trabajos complejos.

El contexto sigue siendo tan importante como la infraestructura. Describir claramente qué quieres construir, por qué y cómo cambia de manera significativa el resultado.

## Más por explorar

Ya has cubierto el flujo principal. Algunas funciones adicionales de la CLI que conviene conocer:

- `/review` para pedir al agente de revisión de código que analice los cambios.
- `/rubber-duck` para conversar sobre un problema y obtener otra perspectiva.
- `/fleet` para orquestar subtareas independientes en paralelo.
- `/worktree` para aislar una tarea independiente.
- `/delegate` para enviar una tarea a Copilot cloud agent.

## Siguientes pasos

¡La mejor forma de mejorar con cualquier herramienta es seguir utilizándola! Úsala con código de producción, proyectos personales y la pequeña aplicación que tienes en mente desde hace años pero que nunca has terminado de crear. Comparte tus aprendizajes con el equipo y aprende de ellos. Y, como siempre, explora la documentación.

Si quieres ampliar Tailspin Toys desde el terminal, continúa con la serie opcional [Foundry Backer Concierge][foundry]. Para comparar otros entornos, explora el [taller de VS Code][vscode], el [taller de la aplicación GitHub Copilot][app] o el [taller de Copilot cloud agent][cloud].

## Recursos

- [Acerca de GitHub Copilot CLI][about-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]
- [Personalizar Copilot CLI][customize-cli]
- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/customizing-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
