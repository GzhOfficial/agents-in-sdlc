---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: MCP con Playwright][previous-lesson] · [Siguiente ejercicio: Gestionar agentes →][next-lesson]

Los agentes personalizados permiten convertir experiencia y estándares del equipo en asistentes reutilizables. Este ejercicio utiliza un agente de accesibilidad para revisar el sitio y mejorar su contraste.

## Qué es un agente personalizado

Un agente personalizado es un perfil Markdown ubicado en `.github/agents/`. Define el propósito del agente, sus instrucciones y las herramientas que puede utilizar.

Los agentes personalizados se diferencian de las habilidades: el agente es el trabajador y las habilidades proporcionan tareas o herramientas reutilizables.

## Revisar el agente de accesibilidad

El proyecto incluye `.github/agents/accessibility.md`.

1. Abre el archivo.
2. Revisa el frontmatter YAML y confirma que contiene `name` y `description`.
3. Examina las responsabilidades principales, las prácticas de accesibilidad y los ejemplos.

> [!CAUTION]
> Los campos `name` y `description` son obligatorios.

## Crear una incidencia

1. Abre el repositorio en GitHub.
2. Selecciona **Issues** y después **New issue**.
3. Selecciona **Blank issue**.
4. Usa el título `Add high contrast mode to website`.
5. Añade la descripción siguiente:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

6. Crea la incidencia.
7. Selecciona **Assign to Copilot** y elige **Accessibility agent** si está disponible.

## Supervisar el trabajo

1. Abre Copilot Chat y selecciona la sesión creada por la incidencia.
2. Observa cómo el agente revisa los archivos y aplica cambios.
3. Revisa las modificaciones en la vista de cambios.
4. Comprueba que conserva la preferencia en local storage y que mantiene una navegación accesible mediante teclado.

## Resumen y pasos siguientes

Has utilizado un agente personalizado para aplicar conocimientos especializados de accesibilidad de forma repetible. A continuación, supervisarás y dirigirás [las sesiones de agentes][next-lesson].

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Crear agentes personalizados en VS Code][create-agents]

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[create-agents]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
