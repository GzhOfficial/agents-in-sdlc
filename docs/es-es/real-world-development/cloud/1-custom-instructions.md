---
title: "Ejercicio 1 - Instrucciones personalizadas (agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Requisitos previos][previous-lesson] · [Siguiente ejercicio: Copilot cloud agent →][next-lesson]

El contexto es fundamental cuando se trabaja con IA generativa. Si una tarea debe realizarse de una forma determinada o existe información que Copilot debe conocer, debes asegurarte de que ese contexto esté disponible. Los [archivos de instrucciones][instruction-files] permiten proporcionar esa orientación para que Copilot comprenda no solo *qué* quieres que haga, sino *cómo* quieres que lo haga.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto específico del proyecto, las directrices de programación y los estándares de documentación mediante instrucciones personalizadas del repositorio y archivos con ámbito por ruta;
- añadirás un nuevo estándar global al archivo `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de los recorridos de VS Code y CLI, aquí no ejecutarás un ejercicio antes/después: Copilot cloud agent trabaja de forma asincrónica en incidencias de GitHub, por lo que el efecto es más difícil de comparar en tiempo real. Verás la influencia del archivo de instrucciones al revisar las solicitudes de incorporación de cambios que genere el agente.

## Archivos de instrucciones

### Escenario

Como cualquier buena empresa de desarrollo, Tailspin Toys tiene directrices y requisitos para sus prácticas de desarrollo. Estos incluyen:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe usar el modo oscuro y tener un aspecto moderno.
- La documentación debe añadirse al código en forma de comentarios TSDoc.
- Debe añadirse al inicio de cada archivo un bloque de comentarios que describa la función del archivo.

Mediante los archivos de instrucciones, garantizarás que Copilot tenga la información necesaria para realizar las tareas conforme a esas prácticas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot para que comprenda mejor tu estilo de programación y tus requisitos. Puedes especificar convenciones de código, bibliotecas y tipos de comentarios preferidos. Puedes crear instrucciones para todo el repositorio o para tipos específicos de archivo según el contexto de la tarea.

Hay dos tipos de archivo de instrucciones:

- `.github/copilot-instructions.md`, un único archivo enviado a Copilot en **todas** las solicitudes del repositorio. Debe contener información del proyecto relevante para la mayoría de las solicitudes de chat o CLI.
- Los archivos `.github/instructions/*.instructions.md` pueden crear directrices para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> Cuando trabajas en el IDE, las instrucciones solo se usan para generar código en Copilot Chat, no para completar código ni sugerir siguientes modificaciones.
>
> Copilot Chat, Copilot CLI y Copilot cloud agent utilizan los archivos globales del repositorio y los archivos `*.instructions.md` con frontmatter `applyTo` cuando generan código.
>
> Finalmente, Copilot [admite instrucciones mediante otros estándares][custom-instructions-support], incluidos AGENTS.md y CLAUDE.md.

## Explorar los archivos de instrucciones del proyecto

Lee los archivos de instrucciones incluidos con el repositorio: hay un `copilot-instructions.md` principal y varios archivos `*.instructions.md` para distintas tareas. Ábrelos en el editor o en la interfaz web de GitHub.

1. Abre `.github/copilot-instructions.md`.
2. Explora el archivo y fíjate en la descripción del proyecto y en secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre la carpeta `.github/instructions`. Verás instrucciones para archivos Astro, la capa de datos de Drizzle, pruebas y otros temas.
4. Abre `.github/instructions/unit-tests.instructions.md`. Fíjate en el campo `applyTo` de la parte superior, que determina a qué archivos se aplican las instrucciones.
5. Abre `.github/instructions/drizzle.instructions.md` y revisa los enlaces a otros archivos de instrucciones y archivos existentes del proyecto.

> [!NOTE]
> La sección **Code formatting requirements** de `copilot-instructions.md` documenta los estándares del proyecto, pero todavía no exige documentación dentro del código. En los pasos siguientes añadirás reglas para comentarios TSDoc y cabeceras de archivo.

## Añadir un nuevo estándar del repositorio

Desde el terminal del codespace, crea una rama para trabajar:

```bash
git checkout -b custom-instructions-cloud
```

Como hemos visto, `.github/copilot-instructions.md` proporciona información global del proyecto a Copilot. Vamos a documentar los estándares de programación del repositorio.

1. Abre de nuevo `.github/copilot-instructions.md`.
2. Localiza la sección **Code formatting requirements**, cerca de la línea 27.
3. Añade las líneas siguientes justo debajo de los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

## Confirmar, enviar y combinar la actualización

El agente en la nube lee los archivos de instrucciones desde la rama a la que apunta la incidencia. Cuando asignes una incidencia a Copilot en el siguiente ejercicio, partirá de `main`, así que los cambios deben llegar a `main`.

1. Prepara y confirma el cambio:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envía la rama:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abre una solicitud de incorporación de cambios desde `custom-instructions-cloud` a `main` en github.com y combínala. El agente en la nube leerá estas instrucciones al trabajar en las incidencias asignadas en el siguiente ejercicio.

## Resumen y pasos siguientes

Has explorado cómo Copilot obtiene contexto de los archivos de instrucciones y has añadido un nuevo estándar global a `.github/copilot-instructions.md`. Verás ese estándar aplicado en las solicitudes de incorporación de cambios que genere el agente en la nube.

A continuación, [asignarás tu primera incidencia a Copilot cloud agent][next-lesson].

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Awesome Copilot — colección de archivos de instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
