---
title: "Ejercicio 1 - Instrucciones personalizadas (cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Requisitos previos][previous-lesson] · [Siguiente ejercicio: Copilot cloud agent →][next-lesson]

El contexto es clave al trabajar con IA generativa. Si una tarea debe realizarse de una forma concreta, o si hay información de fondo que Copilot debería conocer, debes garantizar que ese contexto sea accesible. Los [archivos de instrucciones][instruction-files] sirven para proporcionar esa orientación, de manera que Copilot comprenda no solo qué quieres que haga, sino cómo quieres que lo haga.

En este ejercicio:

- explorarás cómo el contexto específico del proyecto, las directrices de codificación y los estándares de documentación llegan a Copilot mediante instrucciones personalizadas del repositorio y archivos de instrucciones con alcance por ruta.
- añadirás un nuevo estándar global del repositorio a `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de los recorridos de VS Code y CLI, aquí no ejecutarás un prompt de antes/después: Copilot cloud agent trabaja de forma asincrónica en incidencias de GitHub, por lo que el impacto es más difícil de demostrar lado a lado en tiempo real. Verás la influencia del archivo de instrucciones más adelante en este recorrido, cuando revises las solicitudes de incorporación de cambios producidas por cloud agent.

## Archivos de instrucciones

### Escenario

Como cualquier equipo de desarrollo solvente, Tailspin Toys cuenta con directrices y requisitos para las prácticas de desarrollo:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe utilizar el modo oscuro y tener un aspecto moderno.
- La documentación del código debe añadirse mediante comentarios TSDoc.
- Debe añadirse un bloque de comentarios al inicio de cada archivo que describa su finalidad.

Mediante los archivos de instrucciones garantizarás que Copilot disponga de la información adecuada para realizar las tareas según las prácticas destacadas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot, para que comprenda mejor tu estilo de codificación y tus requisitos. Esta función ayuda a orientar las sugerencias y los fragmentos de código más relevantes. Puedes especificar convenciones de codificación, bibliotecas preferidas e incluso los tipos de comentarios que quieres incluir. Puedes crear instrucciones para todo el repositorio o para tipos de archivo concretos según el contexto de la tarea.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo enviado a Copilot en cada solicitud del repositorio. Debe contener información a nivel de proyecto que sea relevante para la mayoría de las solicitudes de chat o CLI enviadas a Copilot. Puede incluir la pila tecnológica, una descripción general de lo que se está creando, buenas prácticas y otras directrices globales.
- Los archivos `.github/instructions/*.instructions.md` pueden crearse para tareas o tipos de archivo específicos. Permiten proporcionar directrices para lenguajes concretos, como TypeScript o Astro, o para tareas como crear un componente de interfaz o un conjunto nuevo de pruebas unitarias.

> [!NOTE]
> Cuando trabajas en tu IDE, los archivos de instrucciones solo se usan para la generación de código en Copilot Chat, no para el autocompletado ni las sugerencias de edición siguiente.
>
> Copilot Chat, Copilot CLI y Copilot cloud agent utilizan tanto los archivos a nivel de repositorio como los archivos `*.instructions.md` con frontmatter `applyTo` al generar código.
>
> Por último, Copilot [admite archivos de instrucciones basados en otros estándares][custom-instructions-support], incluidos los archivos `AGENTS.md` y `CLAUDE.md`.

### Buenas prácticas para gestionar archivos de instrucciones

Una conversación completa sobre la creación de archivos de instrucciones excede el alcance de este taller. Sin embargo, los ejemplos incluidos en el proyecto proporcionan un enfoque representativo. A alto nivel:

- Mantén las instrucciones de `copilot-instructions.md` centradas en la orientación del proyecto, como la descripción de lo que se construye, la estructura del proyecto y las normas globales de codificación.
- Usa archivos `*.instructions.md` para proporcionar instrucciones específicas de tipos de archivo, como pruebas unitarias, componentes Astro o la capa de datos.
- Usa lenguaje natural. Mantén las indicaciones claras y proporciona ejemplos de cómo debe verse el código y cómo no debe verse.

No existe una única forma correcta de crear archivos de instrucciones, igual que no existe una única forma correcta de usar IA. Experimentar te ayudará a descubrir qué funciona mejor en tu proyecto.

> [!TIP]
> Todo proyecto que utilice GitHub Copilot debería tener una colección sólida de archivos de instrucciones. Al explorar los de este proyecto, puedes ver archivos para numerosos tipos de tareas, incluidas [actualizaciones de interfaz][ui-instructions] y [Astro][astro-instructions].
>
> Copilot también puede ayudarte a generar archivos de instrucciones. Cada superficie los expone de forma diferente, por ejemplo **Configure Chat → Generate Agent Instructions** en VS Code o `/init` en Copilot CLI; el ejercicio correspondiente lo indicará cuando sea relevante.
>
> ¿Buscas plantillas o un punto de partida? Explora [awesome-copilot][awesome-copilot], un repositorio lleno de archivos de instrucciones, agentes personalizados y otros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explora los archivos de instrucciones personalizadas de este proyecto

Lee los archivos de instrucciones que incluye el repositorio: hay un `copilot-instructions.md` principal y una colección de archivos `*.instructions.md` para diversas tareas. Ábrelos en el editor o en la interfaz web de GitHub.

1. Abre `.github/copilot-instructions.md`.
2. Explora el archivo y observa la breve descripción del proyecto, así como secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**. En **Code standards**, observa la orientación anidada para **GitHub Actions Workflows**. Esta orientación se aplica a todas las interacciones que puedas tener con Copilot.
3. Abre la carpeta `.github/instructions` y explora su contenido. Verás instrucciones para archivos Astro, la capa de datos Drizzle, pruebas y otros ámbitos.
4. Abre `.github/instructions/unit-tests.instructions.md`. Observa el campo `applyTo` en la parte superior: establece un patrón global relativo a la raíz del repositorio que determina a qué archivos se aplican las instrucciones. Aquí, cualquier archivo de prueba TypeScript, por ejemplo el que coincida con `**/*.test.ts`, encontrará una correspondencia.
5. Observa las instrucciones específicas para crear pruebas unitarias de este proyecto.
6. Por último, abre `.github/instructions/drizzle.instructions.md` y desplázate al final. Observa los enlaces a otros archivos de instrucciones, como `unit-tests.instructions.md`, y a archivos existentes del proyecto. Esto permite dividir conjuntos grandes de instrucciones en archivos reutilizables más pequeños y dirigir a Copilot hacia ejemplos que debe seguir al generar código. Las rutas son relativas al archivo de instrucciones, no a la raíz del repositorio.

> [!NOTE]
> La sección **Code formatting requirements** de `copilot-instructions.md` documenta las normas de codificación del proyecto, pero todavía no exige documentación dentro del código. En los siguientes pasos añadirás reglas para comentarios TSDoc y encabezados de comentario a nivel de archivo.

## Añade un nuevo estándar del repositorio

El siguiente paso es la única edición que realizarás aquí: añade una regla global que exija que la documentación viva dentro del código mediante comentarios TSDoc y encabezados de comentario a nivel de archivo. Cloud agent recogerá esta regla cuando trabaje en las incidencias que le asignarás más adelante.

Antes de editar, crea una rama:

1. Desde el terminal del codespace, crea y activa una rama nueva:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

Como hemos visto, `.github/copilot-instructions.md` proporciona información a nivel de proyecto a Copilot. Vamos a documentar las normas de codificación del repositorio para mejorar las sugerencias de código.

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Localiza la sección **Code formatting requirements**, cerca de la línea 27. Documenta las normas del proyecto, pero todavía no incluye una regla sobre documentación dentro del código, razón por la que el helper generado no tenía comentarios de documentación.
3. Añade las siguientes líneas justo debajo de las normas existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

> [!TIP]
> Como viste en el ejercicio anterior, los archivos de instrucciones pueden crearse a nivel de repositorio, como `.github/copilot-instructions.md`, para directrices globales, o como `*.instructions.md` para lenguajes, tipos de archivo o tareas concretas. El archivo a nivel de repositorio es el lugar adecuado para estándares globales del proyecto, como la regla de comentarios de documentación que acabas de añadir.

## Confirma, envía y combina la actualización

Cloud agent lee los archivos de instrucciones de la rama a la que se dirige la incidencia. Cuando asignas una incidencia a Copilot en el siguiente ejercicio, Copilot se ramifica desde `main`, así que los cambios deben llegar a `main`.

1. Prepara y confirma los cambios:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envía la rama:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abre una solicitud de incorporación de cambios desde `custom-instructions-cloud` hacia `main` en github.com y combínala. Cloud agent leerá estas instrucciones al trabajar en las incidencias asignadas en el siguiente ejercicio.

> [!TIP]
> Si prefieres trabajar directamente en `main` para este taller, puedes omitir la rama y confirmar directamente en `main`. El paso de creación de rama refleja cómo se haría en un proyecto real.

## Resumen y pasos siguientes

Has explorado cómo Copilot obtiene el contexto de los archivos de instrucciones de este proyecto y has añadido un nuevo estándar global a `.github/copilot-instructions.md`. Verás cómo se aplica ese estándar en las solicitudes de incorporación de cambios que cloud agent genere durante el resto del recorrido.

A continuación, [asignarás tu primera incidencia a Copilot cloud agent][next-lesson].

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Cinco consejos para escribir mejores instrucciones personalizadas para Copilot][copilot-instructions-five-tips]
- [Awesome Copilot — colección de archivos de instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
