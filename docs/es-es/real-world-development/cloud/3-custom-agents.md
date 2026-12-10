---
title: "Ejercicio 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] de GitHub Copilot permiten crear asistentes de IA especializados para tareas o ámbitos concretos dentro del flujo de desarrollo. Al definir agentes mediante archivos Markdown en la carpeta `.github/agents` del repositorio, puedes proporcionar a Copilot instrucciones centradas, buenas prácticas, patrones de codificación y conocimientos específicos de un ámbito que lo orienten a realizar determinados tipos de trabajo con mayor eficacia. Los equipos pueden convertir su experiencia en agentes reutilizables: un agente de accesibilidad que exige el cumplimiento de [WCAG][wcag], un agente de seguridad que siga prácticas de codificación segura o un agente de pruebas que mantenga patrones de prueba coherentes.

Los agentes personalizados se definen mediante archivos Markdown dentro de `.github/agents` del proyecto o de forma global en `~/.copilot/agents`. Cada archivo contiene frontmatter YAML con al menos `name` y `description`, seguido de un prompt Markdown que define el comportamiento, la experiencia y las instrucciones del agente.

### Agentes personalizados frente a habilidades de agente

Los agentes personalizados y las [habilidades de agente][agent-skills-concept] tienen cierta superposición lógica. Ambos se definen principalmente mediante archivos Markdown y indican a la IA cómo realizar operaciones. La forma más clara de diferenciarlos es: un **agente personalizado** es el trabajador y las **habilidades** son las herramientas.

Los agentes personalizados tienen su propia ventana de contexto y están diseñados para orquestar habilidades, e incluso otros agentes, como parte de su trabajo. En este laboratorio, el agente personalizado de accesibilidad revisa y actualiza el sitio según las directrices de accesibilidad; como parte de ese trabajo, puede utilizar habilidades como un flujo de trabajo de solicitudes de incorporación de cambios o una habilidad que ejecuta y gestiona pruebas.

> [!NOTE]
> No existe una forma única «correcta» de crear un agente personalizado. Como ocurre con cualquier uso de IA, prueba e itera hasta encontrar lo que funciona mejor en tus entornos y escenarios.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

Explorarás lo siguiente con los agentes personalizados:

- cómo se definen los agentes personalizados.
- cómo asignar una tarea a un agente personalizado.

## Escenario

Tailspin Toys se compromete a garantizar que su plataforma de crowdfunding sea accesible para todos los usuarios, independientemente de sus capacidades o preferencias visuales. Los comentarios recientes de las personas usuarias han señalado que algunas encuentran difícil leer el tema oscuro actual debido a un contraste insuficiente entre el texto y el fondo. Para atender esta preocupación de accesibilidad, el equipo de diseño ha solicitado implementar un modo de alto contraste que se pueda activar y desactivar.

Como la accesibilidad es crítica, quieres garantizar que se implemente lo antes posible. Para ello, utilizarás un agente personalizado que genere la funcionalidad.

## Revisa el agente personalizado de accesibilidad

Ya se ha creado para ti un agente personalizado de accesibilidad. Vamos a revisar su contenido para comprender cómo orientará a Copilot.

Vuelve al codespace y revisa el archivo del agente personalizado de accesibilidad:

1. Abre `.github/agents/accessibility.md`.
2. Observa el frontmatter YAML con los campos `name` y `description`.

> [!CAUTION]
> Los campos `name` y `description` del frontmatter son obligatorios para los agentes personalizados.

3. Después, examina las secciones siguientes, que incluyen:
   - Responsabilidades principales al generar código para un sitio web accesible.
   - Buenas prácticas de accesibilidad.
   - Ejemplos de código HTML, CSS y JavaScript.
   - Una lista de errores y problemas frecuentes.

## Crea y asigna una incidencia

Mission control es la ubicación central desde la que se trabajan todas las tareas de agentes de tu entorno. Puedes asignar tareas a Copilot cloud agent, supervisarlas e incluso redirigirlas y proporcionar orientación adicional. Empecemos asignando a Copilot una tarea para crear el modo de alto contraste.

1. Navega hasta tu repositorio.
2. Selecciona la pestaña Issues.
3. Selecciona **New issue** para abrir el diálogo de creación de incidencias.
4. Selecciona **Blank issue**.
5. Establece el **Title** como `Add high contrast mode to website`.
6. Establece el **Description** como:

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. Selecciona **Create**.
8. En el lateral derecho, selecciona **Assign to Copilot**.
9. Selecciona **Accessibility agent** en la lista de agentes personalizados.

    ![Captura del alta de cloud agent, con el agente personalizado y Accessibility destacados](../../../_images/ex5-select-custom-agent.png)

10. Selecciona **Assign**.
11. Copilot comenzará a trabajar en la tarea en segundo plano.

## Resumen y pasos siguientes

Este ejercicio ha mostrado los [agentes personalizados][custom-agents] de GitHub Copilot: asistentes de IA especializados adaptados a tareas y ámbitos concretos. Con los agentes personalizados puedes convertir la experiencia y las normas del equipo en agentes reutilizables que orienten a Copilot para realizar determinados tipos de trabajo con mayor eficacia.

Has explorado:

- cómo se definen los agentes personalizados.
- cómo asignar una tarea a un agente personalizado.

Mientras Copilot trabaja en el modo de alto contraste, podemos pasar a [supervisar y orientar la sesión del agente][next-lesson] desde mission control.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Preparación para usar agentes personalizados en tu organización][org-custom-agents]
- [Preparación para usar agentes personalizados en tu empresa][enterprise-custom-agents]

---

| [← Ejercicio anterior: GitHub Copilot cloud agent][previous-lesson] | [Siguiente ejercicio: Supervisión y gestión de agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
