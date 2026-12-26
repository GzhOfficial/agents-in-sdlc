---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Requisitos previos][previous-lesson] · [Siguiente ejercicio: Modo agente →][next-lesson]

El contexto es fundamental cuando se trabaja con IA generativa. Si una tarea debe realizarse de una forma determinada o existe información que Copilot debe conocer, hay que hacer que ese contexto esté disponible. Una de las formas principales es utilizar [archivos de instrucciones][instruction-files].

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto del proyecto, las directrices de programación y los estándares de documentación;
- generarás la primera parte del filtrado con las instrucciones actuales;
- añadirás un nuevo estándar global a `.github/copilot-instructions.md`;
- volverás a ejecutar la misma indicación y observarás cómo cambia el código;
- confirmarás la actualización y el trabajo en `main`.

> [!CAUTION]
> El código generado puede variar respecto a los estándares establecidos. Copilot no es determinista. El objetivo es observar la tendencia del comportamiento después de actualizar las instrucciones.

## Archivos de instrucciones

### Escenario

Tailspin Toys tiene requisitos de desarrollo, entre ellos:

- la capa de datos necesita pruebas unitarias;
- la interfaz debe usar el modo oscuro;
- el código debe incluir comentarios TSDoc;
- cada archivo debe comenzar con un comentario que explique su función.

Mediante los archivos de instrucciones, proporcionarás a Copilot la información necesaria.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot. Puedes crear instrucciones para todo el repositorio o para tipos específicos de archivo.

- `.github/copilot-instructions.md` se envía a Copilot en todas las solicitudes del repositorio.
- `.github/instructions/*.instructions.md` proporciona directrices para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> Las instrucciones pueden usar otros estándares admitidos, incluidos AGENTS.md y CLAUDE.md.

## Explorar los archivos de instrucciones del proyecto

1. Abre `.github/copilot-instructions.md`.
2. Revisa las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre `.github/instructions` y explora las instrucciones de Astro, Drizzle, pruebas y otros temas.
4. Abre `.github/instructions/unit-tests.instructions.md` y revisa su campo `applyTo`.
5. Abre `.github/instructions/drizzle.instructions.md` y observa cómo enlaza con otros archivos de instrucciones y archivos existentes.

> [!NOTE]
> La sección **Code formatting requirements** todavía no exige comentarios TSDoc ni cabeceras de archivo. Los añadirás a continuación.

## Crear una rama

1. Vuelve al codespace.
2. Abre una terminal nueva.
3. Crea y activa una rama:

   ```bash
   git checkout -b custom-instructions
   ```

## Usar Copilot Chat antes de actualizar las instrucciones

> [!TIP]
> **Abrir Copilot Chat**
>
> Abre el panel de Copilot Chat y selecciona **New Chat**.

1. Cierra las pestañas de editor abiertas que no sean necesarias.
2. Abre `src/lib/publishers.ts`.
3. Selecciona **Agent** en el selector de agentes.

   ![Captura de pantalla del selector de modo en Copilot Chat](../../../_images/shared-chat-mode-selector.png)

4. Envía:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot explorará el proyecto y aplicará cambios, normalmente en la ayuda y sus pruebas.
6. Observa que la función propuesta usa el cliente `db`, según las convenciones de Drizzle.
7. Comprueba si la propuesta incluye comentarios TSDoc y una cabecera de archivo.

## Añadir un nuevo estándar del repositorio

1. Abre `.github/copilot-instructions.md`.
2. Localiza **Code formatting requirements**.
3. Añade:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda el archivo.

## Ejecutar de nuevo la indicación

1. Selecciona **New Chat**.
2. Vuelve a `src/lib/publishers.ts`.
3. Envía la misma indicación.
4. Observa que el archivo comienza con una cabecera similar a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. Comprueba que la función incluye comentarios TSDoc.

Has hecho que Copilot siga un nuevo estándar del proyecto y lo aplique a código real.

## Confirmar las instrucciones y enviar la rama

1. Ejecuta:

   ```bash
   git status
   ```

2. Prepara y confirma los cambios:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. Envía la rama:

   ```bash
   git push -u origin custom-instructions
   ```

## Crear y combinar una solicitud de incorporación de cambios

Con la rama enviada, pide a Copilot que encuentre la incidencia, cree una PR y la combine:

1. Abre Copilot Chat.
2. Selecciona **Agent**.
3. Solicita:

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Revisa y autoriza las acciones de GitHub cuando se soliciten.
5. Cuando se haya creado la PR, pide:

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

Ya has creado y combinado una solicitud de incorporación de cambios con ayuda de GitHub Copilot.

## Resumen y pasos siguientes

Has explorado cómo Copilot obtiene contexto de los archivos de instrucciones y has observado el cambio producido por un nuevo estándar. A continuación, pondrás esas instrucciones en práctica en [modo agente][next-lesson].

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [5 consejos para escribir mejores instrucciones personalizadas][copilot-instructions-five-tips]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
