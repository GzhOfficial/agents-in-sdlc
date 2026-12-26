---
title: "Ejercicio 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Qué son los agentes personalizados

Los [agentes personalizados][custom-agents-concept] permiten crear asistentes de IA especializados para tareas o ámbitos concretos dentro del flujo de desarrollo. Se definen mediante archivos Markdown en `.github/agents` y proporcionan a Copilot instrucciones, buenas prácticas, patrones de código y conocimientos específicos del dominio.

Los equipos pueden convertir su experiencia en agentes reutilizables: un agente de accesibilidad que aplica [WCAG][wcag], un agente de seguridad que sigue prácticas de programación segura o un agente de pruebas que mantiene patrones coherentes.

Los agentes personalizados se definen con archivos Markdown en `.github/agents` o de forma global en `~/.copilot/agents`. Cada archivo tiene un frontmatter YAML con `name` y `description`, seguido de una indicación Markdown que define el comportamiento y las instrucciones del agente.

### Agentes personalizados frente a habilidades de agente

Los agentes personalizados y las [habilidades de agente][agent-skills-concept] tienen cierta superposición. Ambos se definen principalmente con Markdown e indican a una IA cómo realizar operaciones. La separación más clara es: un **agente personalizado** es el trabajador y las **habilidades** son las herramientas.

En este laboratorio, el agente personalizado de accesibilidad revisa y actualiza el sitio según las directrices de accesibilidad.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Escenario

Tailspin Toys quiere garantizar que su plataforma sea accesible. Los comentarios de las personas usuarias indican que el tema oscuro actual puede ser difícil de leer por falta de contraste. El equipo de diseño ha solicitado un modo de alto contraste que se pueda activar y desactivar.

Como la accesibilidad es crítica, utilizarás un agente personalizado para generar la funcionalidad.

## Revisar el agente personalizado de accesibilidad

El laboratorio ya incluye un agente personalizado para accesibilidad.

1. Vuelve a tu codespace.
2. Abre `.github/agents/accessibility.md`.
3. Revisa el frontmatter YAML, especialmente `name` y `description`.

> [!CAUTION]
> Los campos `name` y `description` del frontmatter son obligatorios para los agentes personalizados.

4. Revisa las responsabilidades principales, las buenas prácticas, los ejemplos de HTML, CSS y JavaScript y la lista de errores frecuentes.

## Crear y asignar una incidencia

Mission control es la ubicación central para trabajar con todos los agentes. Puedes asignar tareas a Copilot cloud agent, supervisarlas y proporcionar orientación.

1. Abre el repositorio.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** y después **Blank issue**.
4. Define el título `Add high contrast mode to website`.
5. Define la descripción:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

6. Crea la incidencia.
7. En el lateral, selecciona **Assign to Copilot**.
8. Selecciona **Accessibility agent**.

    ![Captura de pantalla de la asignación al agente en la nube con el agente personalizado y accesibilidad destacados](../../../_images/ex5-select-custom-agent.png)

9. Selecciona **Assign**.
10. Copilot comenzará a trabajar en segundo plano.

## Resumen y pasos siguientes

Este ejercicio ha mostrado cómo los [agentes personalizados][custom-agents] permiten codificar la experiencia y los estándares del equipo en asistentes reutilizables.

Mientras Copilot trabaja en el modo de alto contraste, puedes pasar a [supervisar y dirigir la sesión del agente][next-lesson] desde Mission control.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Preparar el uso de agentes personalizados en tu organización][org-custom-agents]
- [Preparar el uso de agentes personalizados en tu empresa][enterprise-custom-agents]

| [← Ejercicio anterior: GitHub Copilot cloud agent][previous-lesson] | [Siguiente ejercicio: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
