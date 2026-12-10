---
title: "Ejercicio 4 - Supervisión y gestión de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los últimos ejercicios pediste a Copilot cloud agent que asumiera tres tareas independientes centradas en mejorar la experiencia del usuario y añadir funciones. Aunque cloud agent está diseñado para operar de forma asincrónica y autónoma, seguir el estado de esas tareas sigue siendo importante.

Hay numerosas herramientas disponibles para gestionar las tareas asignadas a cloud agent, incluida [la página de agentes][agents-page] de GitHub.com. Desde este mission control puedes ver todas las tareas de agentes con solicitudes de incorporación de cambios abiertas, explorar las operaciones realizadas e incluso orientar una sesión en curso.

En este ejercicio:

- explorarás la página de agentes para supervisar las tareas de cloud agent.
- orientarás una sesión en curso para solicitar una función adicional.

## Escenario

Después de asignar al agente la creación de un modo de alto contraste, el equipo consideró que sería un buen momento para añadir también un modo claro. Como ya se estaba trabajando en actualizar el estilo del sitio y añadir controles de cambio de tema, parecía lógico incluir esta funcionalidad. Quieres orientar el trabajo del agente para que añada tanto el modo claro como el de alto contraste.

## Revisa las tareas de Copilot cloud agent

Veamos el estado actual de todas las tareas asignadas a Copilot cloud agent.

1. Navega hasta la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Observa la lista de tareas, tanto en el panel principal como en el lateral. Deberías ver las tareas asignadas a Copilot, entre ellas:
   - Actualización de la documentación del código.
   - Generación de APIs para modificar juegos.
   - Añadir un modo de alto contraste al sitio web.
3. Selecciona una de las tareas en ejecución. Revisa las operaciones realizadas por Copilot. Pueden incluir:
   - Extraer el código del repositorio.
   - Crear el entorno de trabajo de Copilot.
   - Configurar servidores MCP.
   - Ejecutar los pasos necesarios para completar la tarea asignada.

> [!NOTE]
> Los pasos exactos varían según el estado del trabajo de Copilot y el enfoque que haya utilizado.

4. Observa también el panel de solicitudes de incorporación de cambios situado a la derecha. Permite ver la PR y los archivos modificados para una supervisión adicional.

## Orienta a cloud agent

Ahora que has visto las tareas activas, pidamos a Copilot que incluya el modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con la incorporación de un modo de alto contraste. El título exacto variará según el nombre que use Copilot y el estado actual del trabajo.

   ![Sesión de accesibilidad en mission control](../../../_images/ex6-accessibility-session.png)

2. Observa la sesión durante unos minutos, hasta que indique que ha terminado la configuración y ha comenzado a trabajar.
3. En el diálogo **Steer active session while Copilot is working**, añade el siguiente prompt:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Captura de una tarea de cloud agent con el diálogo para orientar la sesión activa resaltado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar el prompt.
5. Observa cómo Copilot reconoce el prompt y lo incorpora a su flujo.

## Deja que Copilot termine el trabajo

Como antes, Copilot se pondrá manos a la obra con la tarea actualizada. Incorporará la nueva solicitud a su flujo después de terminar el paso concreto en el que estaba trabajando cuando enviaste el mensaje.

Como antes, este proceso tardará varios minutos, así que es un buen momento para hacer una pausa y reflexionar sobre todo lo que has aprendido y explorado.

## Resumen y pasos siguientes

Este ejercicio ha presentado la página de agentes de Copilot, tu centro de control para supervisar y orientar las tareas de GitHub Copilot cloud agent. Desde este mission control puedes seguir todas las tareas activas y completadas, revisar el trabajo realizado e incluso redirigir tareas en curso para ajustar el alcance o proporcionar orientación adicional.

Has explorado:

- mission control y la página de agentes para supervisar las tareas de cloud agent.
- la redirección de una sesión en curso para solicitar funcionalidad adicional.

Con Copilot completando las funciones de accesibilidad, podemos pasar a [iterar sobre las solicitudes de incorporación de cambios creadas por Copilot][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Ejercicio anterior: Agentes personalizados][previous-lesson] | [Siguiente ejercicio: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
