---
title: "Ejercicio 9 - Comandos de barra en GitHub Copilot CLI"
description: "Explora comandos de barra para gestionar el contexto, seleccionar modelos, compartir sesiones y delegar opcionalmente en la nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como cualquier buena herramienta CLI, GitHub Copilot CLI incluye muchos comandos de barra para interactuar con ella. Estos comandos exponen funciones avanzadas, información de segundo plano y opciones de configuración adicionales. Ya has usado comandos como `/diff`, `/mcp`, `/skills`, `/agent` y `/pr`. Vamos a explorar otros útiles.

En este ejercicio:

- usarás `/context` y `/compact` para explorar cómo Copilot gestiona el contexto de la conversación.
- usarás `/model` para explorar los modelos disponibles.
- aprenderás cómo `/share` puede exportar o compartir una sesión.
- explorarás comandos opcionales para el trabajo paralelo, los worktrees y la delegación a cloud agent.

## Escenario

Ya hemos terminado el flujo principal de la CLI. Ahora vamos a revisar algunas funciones adicionales: gestión del contexto, cambio de modelos, uso compartido de sesiones y delegación opcional a [Copilot cloud agent][about-cloud-agent].

## Explora el contexto de Copilot CLI

Cuando trabajas en tareas mayores o más complejas, puedes alcanzar el límite máximo de la ventana de contexto del modelo. Copilot CLI compacta automáticamente la conversación cuando hace falta, y tú puedes inspeccionarla o compactarla mediante comandos de barra.

1. Vuelve a tu Codespace y inicia Copilot CLI desde la raíz del repositorio si todavía no está abierto.
2. Introduce:

   ```plaintext
   /context
   ```

3. Observa el modelo, el uso actual de tokens y cómo se divide el contexto entre las instrucciones del sistema, las herramientas, los mensajes y el espacio libre.
4. Compacta la conversación:

   ```plaintext
   /compact
   ```

5. Introduce `/context` de nuevo y compara el resultado. Puede que no haya un cambio drástico si la conversación ya era pequeña.

> [!NOTE]
> Copilot CLI compacta automáticamente el contexto a medida que se llena la ventana. Usa `/compact` cuando quieras elegir el momento. Usa `/clear` o `/new` cuando cambies a una tarea ajena y quieras una conversación nueva.

## Elige tu modelo

Los distintos modelos tienen diferentes puntos fuertes y los desarrolladores tienen distintas preferencias. Copilot CLI permite listar y seleccionar el modelo que quieras usar.

1. Introduce:

   ```plaintext
   /model
   ```

2. Explora los modelos disponibles y la información de uso.
3. Conserva el modelo actual, selecciona otro o pulsa <kbd>Esc</kbd> para cerrar la lista.

## Comparte una sesión

Trabajar en equipo y compartir los aprendizajes ayuda a todos a mejorar el uso de las herramientas de IA. El comando `/share` puede exportar una sesión a un archivo Markdown o HTML, crear un enlace compartible o publicar un gist de GitHub.

1. Introduce `/help` y revisa las opciones de `/share` disponibles en la versión instalada.
2. Si quieres compartir esta sesión, elige el destino que se adapte a tus necesidades, por ejemplo `/share file` para una exportación Markdown local.
3. Revisa el contenido exportado antes de enviarlo a otra persona o publicarlo. Las exportaciones de sesión pueden incluir prompts, respuestas y detalles del proyecto.

Publicar un enlace o gist es opcional. No publiques contenido del repositorio o de la conversación que tu equipo no tenga intención de compartir.

## Opcional: amplía el trabajo o delega

El taller principal está terminado. Copilot CLI también proporciona comandos para tareas mayores:

- `/fleet` puede dividir subtareas independientes entre subagentes y ejecutarlas en paralelo.
- `/worktree` puede crear un worktree de Git aislado para una tarea independiente.
- `/delegate` puede enviar una tarea a Copilot cloud agent, que trabaja de forma asincrónica y puede abrir una solicitud de incorporación de cambios.

Estos comandos son opcionales, porque pueden crear worktrees adicionales o trabajo remoto. Antes de probarlos, empieza una tarea nueva y bien acotada, y revisa el resultado mediante el flujo normal. Si quieres profundizar en el trabajo asincrónico con agentes, continúa con el [taller de cloud agent][cloud-workshop].

## Resumen y pasos siguientes

El uso de comandos de barra en Copilot CLI permite configurarlo, compartir sesiones y ver qué ocurre entre bastidores. En este ejercicio:

- has usado `/context` y `/compact` para explorar cómo Copilot gestiona el contexto de la conversación.
- has usado `/model` para explorar los modelos disponibles.
- has aprendido cómo `/share` puede exportar o compartir una sesión.
- has explorado comandos opcionales para trabajo paralelo, worktrees y delegación a cloud agent.

¡Hay más comandos de barra disponibles y mucho más que explorar con Copilot CLI! Cerremos este recorrido [revisando lo que hemos aprendido][next-lesson] y algunas formas de seguir aprendiendo.

## Recursos

- [Referencia de comandos de Copilot CLI][cli-reference]
- [Gestión del contexto en Copilot CLI][context-management]
- [Acerca de Copilot cloud agent][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
