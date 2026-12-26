---
title: "Ejercicio 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Instrucciones personalizadas][previous-lesson]

Pocas organizaciones no tienen deuda técnica. Puede tratarse de problemas de seguridad sin resolver, código heredado que requiere actualizaciones o solicitudes de funcionalidades que llevan mucho tiempo en la lista de trabajo pendiente. GitHub Copilot cloud agent puede realizar tareas como actualizar código y añadir funcionalidades de forma autónoma. Cuando termina, genera una solicitud de incorporación de cambios en borrador lista para que una persona desarrolladora la revise.

En este ejercicio explorarás:

- cómo personalizar el entorno para generar código;
- cómo garantizar operaciones seguras;
- la importancia de definir incidencias con un alcance claro;
- cómo asignar incidencias a Copilot.

## Escenarios

Tailspin Toys quiere abordar parte de su deuda técnica. Las personas contratadas inicialmente dejaron la documentación en un estado deficiente: no existe prácticamente ninguna. Como primer paso, quieren añadir comentarios TSDoc a todas las funciones exportadas.

El equipo de diseño también quiere mejorar el descubrimiento de juegos. Quiere que la página de detalles muestre juegos relacionados de la misma categoría. No necesita una implementación pulida, solo algo que permita probar la aceptación de la experiencia de usuario.

Ambas tareas pueden despriorizarse con facilidad y son adecuadas para asignarlas a Copilot cloud agent. El agente podrá trabajar de forma asincrónica mientras tú te concentras en otras tareas y, después, podrás revisar su trabajo.

## Presentación de GitHub Copilot cloud agent

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede realizar tareas en segundo plano como lo haría una persona desarrolladora. Puedes [asignar una incidencia de GitHub a Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Al asignarla, Copilot crea una solicitud de incorporación de cambios en borrador para seguir el progreso, configura un entorno y comienza a trabajar. Puedes consultar la sesión mientras está activa o después de finalizar.

## Importancia de las instrucciones bien delimitadas

No hay magia en GitHub Copilot: no puedes omitir el análisis. Incluso las operaciones sencillas tienen complejidad. [Define bien las tareas de Copilot cloud agent][cloud-agent-best-practices]. Trátalo como una programación en pareja asistida por IA: trabaja por etapas, aprende, experimenta y adapta el enfoque.

## Instrucciones personalizadas de este repositorio

Antes de asignar trabajo a Copilot cloud agent, revisa los archivos de instrucciones incluidos en el repositorio:

- `.github/copilot-instructions.md`: consulta la sección **Code standards**, especialmente las convenciones de TypeScript y los comentarios TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observa el frontmatter `applyTo`, que limita estas instrucciones a archivos `**/*.test.ts`.

Cuando asignes la incidencia `Code lacks documentation`, revisa la solicitud de incorporación de cambios resultante para comprobar los comentarios TSDoc, las convenciones de TypeScript y las cabeceras de archivo.

## Configurar el entorno de desarrollo

Crear código suele requerir un entorno específico y scripts de configuración. Copilot cloud agent usa [GitHub Actions][github-actions] para crear su entorno. Puedes personalizarlo mediante un [flujo de trabajo de configuración][setup-workflow] en `.github/workflows/copilot-setup-steps.yml`.

Este taller ya incluye configuración para Node.js, las dependencias del proyecto, los navegadores de Playwright y la base de datos SQLite migrada y sembrada:

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Set up the database
        run: npm run db:setup
```

El flujo contiene un único trabajo llamado `copilot-setup-steps`, que GitHub Actions ejecuta antes de que Copilot empiece a trabajar. El activador `workflow_dispatch` permite ejecutar el flujo manualmente desde la pestaña **Actions**.

## Añadir documentación

La documentación obsoleta o ausente ralentiza el mantenimiento y dificulta incorporar a nuevas personas al equipo. Copilot destaca creando documentación, por lo que esta incidencia es adecuada para asignarla a cloud agent.

1. Abre el repositorio en github.com.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** y después **Blank issue**.
4. Define el título `Code lacks documentation`.
5. Define la descripción:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. Crea la incidencia.
7. En el lateral, selecciona **Assign to Copilot** y confirma la asignación.
8. Abre la solicitud de incorporación de cambios generada, titulada algo similar a `[WIP]: Code lacks documentation`.
9. Espera a que aparezca la lista de tareas y, después, selecciona **View session** para seguir el trabajo.

## Añadir una sección de juegos relacionados

Vamos a asignar al agente una segunda tarea paralela:

1. Crea una incidencia con el título `Show related games on the game details page`.
2. Añade los requisitos:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

3. Crea la incidencia y selecciónala **Assign to Copilot**.
4. Deja que Copilot trabaje en segundo plano y dedica la atención a otras tareas.

## Resumen y pasos siguientes

Este ejercicio ha mostrado cómo asignar incidencias a Copilot cloud agent para trabajar de forma asincrónica. Has explorado la configuración del entorno, la seguridad, el alcance de las tareas y el proceso de asignación.

Ahora puedes pasar a [crear y utilizar agentes personalizados][next-lesson].

## Recursos

- [Acerca de Copilot cloud agent][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas de configuración de Copilot cloud agent][cloud-agent-best-practices]

| [Siguiente ejercicio: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
