---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Ejercicio anterior: Supervisar agentes][previous-lesson] |
|:--|

## Revisar el trabajo

A lo largo de este laboratorio has trabajado con GitHub Copilot en varias tareas de mejora de la experiencia de usuario y nuevas funcionalidades. Has pedido documentación, una sección de juegos relacionados y funciones de accesibilidad. Ahora revisarás los cambios y, si es necesario, proporcionarás comentarios.

### Escenario

Los principios de diseño de software y DevOps no cambian con la IA generativa. Hay que revisar siempre el código generado y seguir el proceso habitual de DevOps. Con esa idea, revisaremos las propuestas de Copilot antes de entregarlas al resto del equipo.

## Seguridad y Copilot cloud agent

Como Copilot cloud agent realiza su trabajo de forma asincrónica y sin supervisión directa, existen límites de seguridad:

- Copilot tiene acceso de lectura al repositorio y acceso de escritura solo a la rama que utiliza.
- El agente se ejecuta dentro de GitHub Actions en un entorno separado y temporal.
- Los flujos de trabajo de GitHub Actions requieren aprobación humana.
- [El acceso a recursos externos está limitado de forma predeterminada][agent-firewall], incluidos los servidores MCP.

## Revisar la documentación generada

Empieza por la primera solicitud de incorporación de cambios de Copilot: la documentación del código.

1. Abre el repositorio en github.com.
2. Selecciona **Pull Requests**.
3. Abre la PR titulada algo similar a **Add missing documentation**.

> [!NOTE]
> Si Copilot todavía está trabajando, la PR tendrá la marca **[WIP]**. Espera a que termine; puede tardar varios minutos.

4. Selecciona la pestaña **Files changed** y revisa los cambios.

   ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

5. Examina los comentarios TSDoc, las convenciones de TypeScript y las cabeceras de los archivos. Los cambios exactos pueden variar.
6. Vuelve a la pestaña **Conversation** y busca workflows que estén esperando aprobación.
7. Si aparecen, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar workflows](../../../_images/shared-approve-workflows.png)

8. Comprueba que las comprobaciones del proyecto finalizan correctamente.

## Solicitar cambios a GitHub Copilot

Puedes comentar en una PR o señalar una línea concreta para pedir cambios a Copilot. Etiqueta **@copilot** como harías con cualquier integrante del equipo.

- Añade cabeceras descriptivas a los archivos.
- Añade comentarios TSDoc a archivos de TypeScript y Astro.
- Crea un README que describa la estructura de la aplicación.

1. Añade un comentario solicitando cambios y etiqueta **@copilot**.
2. Selecciona **View Session** para observar cómo Copilot realiza las modificaciones.
3. Vuelve a la solicitud de incorporación de cambios mediante **Back to pull request**.

   ![Volver a la PR](../../../_images/ex7-back-to-pr.png)

4. Cuando Copilot termine, revisa el nuevo commit en **Files changed**.
5. Si estás satisfecho, convierte la PR de borrador a lista para revisar y combínala en `main`.

   ![Convertir la PR a lista para revisar](../../../_images/ex7-ready-for-review.png)

## Revisar la funcionalidad de juegos relacionados

1. Abre la PR titulada algo similar a **Show related games on the game details page**.
2. Revisa el código generado en **Files changed**.
3. Comprueba que aparecen las workflows pendientes y apruébalas si corresponde.
4. Opcionalmente, cambia a la rama en tu Codespace y ejecuta:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Puedes pedir a Copilot que cambie el número de juegos relacionados o que mejore la documentación mediante un comentario en la pestaña **Conversation**.

## Revisar las funcionalidades de accesibilidad

Revisa la PR que contiene el modo de alto contraste y el modo claro.

1. Abre la PR correspondiente.
2. Selecciona **Files changed** y revisa:
   - los controles para cambiar de modo;
   - el uso de local storage;
   - los estilos de los modos de alto contraste y claro;
   - los atributos de accesibilidad;
   - el JavaScript o TypeScript que gestiona el cambio de modo.
3. Aprueba las workflows pendientes si corresponde.
4. Opcionalmente, cambia a la rama y prueba los controles en el navegador:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Comprueba que los modos funcionan y mantienen la preferencia después de recargar la página.

## Ejercicio opcional: seguir delegando

Asigna otras incidencias reales a Copilot. Algunas ideas:

- crear un formulario de interés de financiación;
- implementar paginación en la lista de juegos;
- añadir validación y gestión de errores a las funciones de acceso a datos.

## Resumen

Has completado el recorrido del agente en la nube. Has:

- inspeccionado los archivos de instrucciones y observado su efecto;
- asignado incidencias y supervisado el trabajo asincrónico;
- creado y utilizado un agente personalizado de accesibilidad;
- dirigido una sesión activa desde la página de agentes;
- revisado e iterado sobre las solicitudes de incorporación de cambios.

## Revisión y pasos siguientes

Para seguir explorando, los otros recorridos complementan lo aprendido:

- **[Recorrido de VS Code](../../vscode/)**: modo agente de Copilot Chat e integración MCP.
- **[Recorrido de CLI](../../cli/)**: dos cambios revisados con modos Plan y Autopilot, habilidades, agente QA, Playwright MCP y Agent Merge.

En tu repositorio puedes asignar incidencias de refactorización o cobertura de pruebas y crear agentes personalizados para otros ámbitos.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de Copilot agents][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas de configuración de Copilot cloud agent][cloud-agent-best-practices]
- [Configurar el firewall de Copilot cloud agent][agent-firewall]

| [← Ejercicio anterior: Supervisar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
