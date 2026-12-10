---
title: "Ejercicio 3 - Modos de agente: Plan y Autopilot"
description: "Usa Plan para acordar un enfoque, Autopilot para crear el filtrado a partir de una incidencia y el modo Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Empezamos añadiendo una función pequeña al proyecto. Los cambios mayores requieren un proceso más sólido. Por suerte, GitHub Copilot CLI está diseñado para trabajar con el flujo existente de una organización y así garantizar que construyamos lo correcto del modo adecuado. Este es el primero de varios ejercicios en los que seguirás un proceso habitual de desarrollo dirigido por agentes: empezarás con una incidencia para generar una función nueva, comprobarás que el código sea válido, que la función se comporte como se espera y que finalmente pueda combinarse.

> [!NOTE]
> Utilizarás la misma conversación y rama mientras avanzas por el flujo de trabajo de la función. Lo habitual sería tener ramas o PR distintas para los distintos tipos de archivo, pero aquí tomaremos un atajo para centrarnos en los conceptos principales.

En este ejercicio:

- iniciarás una conversación nueva de Copilot desde una incidencia de GitHub.
- definirás los requisitos en el modo Plan.
- implementarás la función nueva con el modo Autopilot.
- revisarás el código.
- validarás la función manualmente en un navegador reenviado.

A medida que avances en esta función, actualizarás las instrucciones del repositorio, personalizarás la habilidad existente `quality-checks`, añadirás la validación MCP, crearás un agente de QA y abrirás la PR de la función.

## Escenario

El catálogo de Tailspin Toys crece y los visitantes necesitan reducir los juegos por categoría y editor. La incidencia del backlog describe la función, pero detalles como la combinación de categorías necesitan acuerdo antes de escribir código. Utilizarás el modo Plan para resolver esas decisiones y, después, autorizarás una implementación acotada con Autopilot.

## Contexto

Introducir agentes de codificación con IA en el flujo de desarrollo no cambia los fundamentos. Si acaso, los hace todavía más importantes. La mayoría de los desarrolladores siguen un flujo parecido a este:

1. Empieza desde una incidencia registrada que describe lo que hay que hacer.
2. Crea un plan de lo que debe construirse.
3. Construye y revisa el código.
4. Ejecuta las pruebas para validar el código.
5. Valida manualmente la función nueva.
6. Crea una solicitud de incorporación de cambios (PR).
7. Cuando el código haya sido revisado y el proceso de integración continua haya finalizado, combina el código.

> [!NOTE]
> Según tu equipo y organización, los detalles exactos pueden variar. Pero la mayoría será una variante del flujo descrito.

Si sigues este enfoque estándar, garantizarás que el código generado por IA cumple los requisitos establecidos y pasa el mismo proceso de revisión que el código escrito a mano.

## Modos de conversación

El **modo de conversación** controla cuánta autonomía tiene el agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar entre modos:

- **Interactive**: tú y el agente trabajáis juntos. El agente propone cambios y espera tus indicaciones antes de continuar.
- **Plan**: el agente crea primero un plan y no puede editar los archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma: escribe código, ejecuta pruebas y repite el proceso hasta completar la tarea.

Empieza en el modo Plan, revisa el plan y, después, usa Autopilot para implementarlo.

## Empieza desde la incidencia

Antes de empezar con el trabajo de filtrado, vuelve a tu Codespace y asegúrate de que el repositorio y el terminal estén preparados.

1. Vuelve a tu Codespace. Si está detenido, reinícialo antes de continuar.
2. Confirma que la PR de valoraciones con estrellas esté combinada.
3. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Actualiza `main` y crea una rama para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
7. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
8. Usa las teclas de dirección para destacar la incidencia titulada **Allow users to filter games by category and publisher**.
9. Pulsa <kbd>C</kbd> para añadir la incidencia al prompt y volver a la pestaña **Session**.

Observa cómo el prompt empieza ahora con `#7` (o un número similar). El carácter `#` permite incorporar al contexto una incidencia o PR de GitHub.

## Planifica la función de filtrado

Planificar te permite definir el enfoque que se seguirá para implementar una función o realizar tareas antes de entregárselo a Copilot. Siempre conviene dedicar un poco de tiempo a la planificación de cualquier tarea compleja. Cambiemos al modo Plan y pidamos a Copilot que cree el plan.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar al modo Plan. Confirma que el indicador situado debajo del prompt muestra **Plan**.
2. Después de la referencia a la incidencia añadida en el paso anterior, introduce el siguiente prompt:

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot empieza a construir el plan. Primero explorará el proyecto y, después, determinará el mejor enfoque.

3. Durante el proceso, Copilot puede hacer preguntas sobre cómo deben funcionar las capacidades de filtrado. Respóndelas según tus preferencias. ¡Aquí no hay respuestas incorrectas!
4. Cuando el plan esté terminado, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para ampliar el plan.
5. Desplázate hacia arriba y hacia abajo para revisar el plan.
6. Pide a Copilot que revise cualquier parte del plan que no coincida con tus decisiones.

## Aprueba Autopilot

Una vez escrito y revisado el plan, ¡ya puedes implementarlo! Vamos a dejar que Copilot haga su trabajo mediante Autopilot.

Autopilot permite a Copilot repetir el proceso sobre el problema hasta que considera que está terminado.

1. Selecciona **Accept plan and build on autopilot (recommended)** o la opción de tu versión instalada con una etiqueta similar.
2. Confirma que el indicador situado debajo del prompt muestra **Autopilot**.
3. Observa cómo Copilot repite el proceso según el plan establecido, genera código y ejecuta las pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato, así que revisa primero el plan. Si Copilot informa de que faltan dependencias o de que hay un conflicto de puerto, resuelve el problema de configuración antes de considerar las comprobaciones completas.

## Revisa y verifica la implementación

Cuando el código esté generado, debe revisarse antes de combinarse, igual que cualquier otro código. Vamos a revisar el código y ejecutar el sitio para asegurarnos de que todo funciona correctamente.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en el modo Interactive. Confirma que el indicador ya no muestra **Plan** ni **Autopilot**.
2. Introduce `/diff` y examina la implementación del filtrado y las pruebas.
3. Compara el resultado con la incidencia y las decisiones tomadas durante la planificación.
4. Cuando hayas revisado el código, pulsa <kbd>Esc</kbd> para salir de la vista de diferencias.
5. Revisa la salida de las comprobaciones del proyecto y pide a Copilot que resuelva los errores.

## Explora la nueva funcionalidad

Vale, el código parece correcto, pero ¿funciona? Vamos a iniciar la aplicación como antes y abrir el sitio mediante el puerto reenviado de Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba el filtrado por categoría, el filtrado por editor y las combinaciones acordadas en el plan.
4. Confirma que el comportamiento de restablecimiento y de resultados vacíos coincide con la incidencia y tus decisiones.
5. Vuelve a tu Codespace y pide a Copilot que detenga el servidor de desarrollo iniciado.

## Resumen y pasos siguientes

Has utilizado distintos modos de conversación para crear y revisar una función. En este ejercicio:

- has iniciado una conversación nueva de Copilot desde una incidencia de GitHub.
- has definido los requisitos en el modo Plan.
- has implementado la función nueva con el modo Autopilot.
- has revisado el código.
- has validado la función manualmente en un navegador reenviado.

A continuación, profundizaremos un poco más en cómo se genera el código y cómo puede seguir las prácticas documentadas mediante [las instrucciones personalizadas][next-lesson].

## Recursos

- [Autopilot en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-command-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-command-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
