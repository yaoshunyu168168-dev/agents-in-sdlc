---
title: "Ejercicio 4 - Orientar a Copilot con instrucciones personalizadas"
description: "Explora las instrucciones del repositorio, añade un estándar de documentación y aplícalo al código de filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El contexto es clave cuando trabajas con IA generativa. Si una tarea debe realizarse de una forma concreta, debes poner esa orientación a disposición de Copilot. Los [archivos de instrucciones][instruction-files] describen no solo qué código quieres, sino cómo debe estructurarse. Ahora que has creado el filtrado, explorarás las instrucciones que Copilot ha utilizado, añadirás un estándar de documentación y lo aplicarás al código.

En este ejercicio:

- explorarás cómo las instrucciones del repositorio y los archivos de instrucciones con alcance por ruta llegan al agente.
- actualizarás el archivo de instrucciones para garantizar que se sigan las normas de codificación.
- observarás el impacto de los archivos de instrucciones en el código.

## Escenario

Como corresponde a un buen equipo de desarrollo, Tailspin Toys cuenta con un conjunto de directrices y requisitos para las prácticas de desarrollo, entre ellos:

- Los comentarios deben explicar la intención y las decisiones no evidentes, en lugar de repetir el código.
- Las funciones exportadas de `db/` y `src/lib/` deben documentar su finalidad, parámetros y valores de retorno con TSDoc/JSDoc, incluido un argumento `db` inyectable cuando exista.
- Los componentes reutilizables de Astro deben documentar los contratos de sus `Props`, y los comentarios deben mantenerse actualizados cuando cambie el código relacionado.
- Deben conservarse las instrucciones existentes de formato y lint.

Mediante los archivos de instrucciones, garantizarás que Copilot disponga de la información correcta para realizar las tareas según las prácticas destacadas.

## Archivos de instrucciones

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot para que comprenda mejor tu estilo de programación y tus requisitos. Esta función permite orientar las sugerencias y los fragmentos de código más relevantes. Puedes crear instrucciones para todo el repositorio o para tipos de archivo concretos, según el contexto de una tarea.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo de instrucciones que se envía a Copilot en cada solicitud del repositorio. Debe contener información a nivel de proyecto relevante para la mayoría de las solicitudes.
- Los archivos `.github/instructions/*.instructions.md`, que proporcionan directrices para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> Otros formatos de instrucciones y su compatibilidad varían según el entorno. Antes de confiar en un formato concreto, consulta la [referencia de compatibilidad de instrucciones personalizadas][custom-instructions-support].

## Explora los archivos de instrucciones personalizadas de este proyecto

Para empezar, el proyecto inicial ya incluye un conjunto de archivos de instrucciones. Vamos a explorar qué contiene antes de realizar un cambio y comprobar su efecto.

1. Vuelve a tu Codespace.
2. En el editor de Codespaces, no en el terminal, abre `.github/copilot-instructions.md`.
3. Explora el archivo y observa la breve descripción del proyecto y su orientación de codificación. Estas instrucciones se aplican a todas las interacciones con Copilot en este repositorio.
4. Abre la carpeta `.github/instructions` y explora los archivos. Verás instrucciones para archivos Astro, la capa de datos Drizzle, pruebas y otros ámbitos.
5. Abre `.github/instructions/unit-tests.instructions.md`. Observa el campo `applyTo` en la parte superior: establece un patrón global que determina a qué archivos se aplican las instrucciones.
6. Abre `.github/instructions/drizzle.instructions.md` y observa sus enlaces a otros archivos de instrucciones y archivos existentes del proyecto. Esto permite dividir conjuntos de instrucciones más grandes en archivos reutilizables más pequeños y dirigir a Copilot hacia ejemplos que debe seguir.

## Actualiza los archivos de instrucciones según la orientación del equipo

Aunque los archivos existentes son un buen punto de partida, todavía existe una carencia. Modifiquemos el archivo principal `copilot-instructions.md` para garantizar que el TypeScript recién generado incluya comentarios TSDoc.

1. En `.github/copilot-instructions.md`, localiza la sección titulada **Code formatting guidance**, que debería estar alrededor de la línea 35.
2. Añade lo siguiente como último elemento:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

El archivo se guardará automáticamente.

## Usa la orientación actualizada

Copilot CLI carga las instrucciones del repositorio cuando empieza una conversación. Después de guardar las instrucciones actualizadas, sal y reanuda la conversación de filtrado para que Copilot empiece con la nueva orientación sin perder el contexto de la función.

1. Si la conversación de filtrado sigue abierta, introduce `/exit` para cerrarla. Copilot CLI guarda las conversaciones automáticamente.
2. Desde la raíz del repositorio, en la rama `game-filters-cli`, reanuda la conversación guardada:

   ```bash
   copilot --resume
   ```

   Si se solicita, selecciona la conversación de filtrado y confirma que la rama `game-filters-cli` está activada.
3. Pide a Copilot que aplique la orientación actualizada:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. Introduce `/diff` y revisa los archivos TypeScript modificados. Observa los comentarios TSDoc recién generados y confirma que explican el código con precisión.

## Resumen y pasos siguientes

Has explorado cómo Copilot CLI obtiene el contexto de los archivos de instrucciones y has aplicado un estándar nuevo a la función. Más concretamente:

- has explorado cómo las instrucciones del repositorio y los archivos de instrucciones con alcance por ruta llegan al agente.
- has actualizado el archivo de instrucciones para garantizar que se sigan las normas de codificación.
- has observado el impacto de los archivos de instrucciones en el código.

A continuación, [personalizarás y ejecutarás la habilidad reutilizable quality-checks][next-lesson] para garantizar que lint y las pruebas se ejecuten de forma coherente.

## Recursos

- [Añadir instrucciones personalizadas para Copilot CLI][instruction-files]
- [Compatibilidad de instrucciones personalizadas][custom-instructions-support]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Awesome Copilot — una colección de archivos de instrucciones y otros recursos][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
