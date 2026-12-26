---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los ejercicios anteriores pediste a Copilot cloud agent que asumiera tres tareas distintas. Aunque el agente está diseñado para operar de forma asincrónica y autónoma, supervisar esas tareas sigue siendo importante.

GitHub ofrece varias herramientas para gestionar las tareas asignadas al agente, incluida la [página de agentes][agents-page]. Desde esta página puedes ver todas las tareas del agente que tienen solicitudes de incorporación de cambios abiertas y consultar las operaciones realizadas.

En esta lección:

- explorarás la página de agentes para supervisar las tareas;
- dirigirás una sesión activa para solicitar otra funcionalidad.

## Escenario

Después de pedir al agente que creara un modo de alto contraste, el equipo decidió que sería apropiado añadir también un modo claro. Como ya se está trabajando en los estilos y los controles, quieres dirigir al agente para que añada ambos modos.

## Revisar las tareas de Copilot cloud agent

1. Abre la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Revisa la lista principal y la lista lateral de tareas asignadas a Copilot, como:
   - actualizar la documentación;
   - generar API para modificar juegos;
   - añadir un modo de alto contraste.
3. Selecciona una tarea activa y revisa los pasos realizados por Copilot: comprobar el código, crear el entorno, configurar servidores MCP y completar el trabajo asignado.

> [!NOTE]
> Los pasos exactos varían según el estado del trabajo y el enfoque utilizado.

4. Fíjate en el panel de solicitudes de incorporación de cambios situado a la derecha para supervisar los archivos modificados.

## Dirigir el agente en la nube

Pide a Copilot que incluya el modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con la adición del modo de alto contraste.

   ![Sesión de accesibilidad en Mission control](../../../_images/ex6-accessibility-session.png)

2. Espera unos minutos hasta que el agente indique que ha terminado la configuración y haya iniciado el trabajo.
3. En el cuadro **Steer active session while Copilot is working**, añade:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Captura de pantalla de la tarea del agente en la nube con el cuadro para dirigir la sesión destacado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd>.
5. Observa cómo Copilot reconoce la indicación y la incorpora a su flujo.

## Dejar trabajar a Copilot

Copilot incorporará la nueva solicitud a su flujo después de terminar el paso que estaba realizando cuando enviaste el mensaje. Como antes, tardará varios minutos.

## Resumen y pasos siguientes

Este ejercicio ha mostrado cómo usar la página de agentes como centro de control para supervisar y dirigir las tareas de Copilot cloud agent. Has podido seguir las tareas, revisar el trabajo y redirigir una sesión activa.

A continuación, podrás [iterar sobre las solicitudes de incorporación de cambios creadas por Copilot][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

| [← Ejercicio anterior: Agentes personalizados][previous-lesson] | [Siguiente ejercicio: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
