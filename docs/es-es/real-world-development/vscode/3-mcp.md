---
title: "Ejercicio 3 - MCP con Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Modo agente][previous-lesson] · [Siguiente ejercicio: Agentes personalizados →][next-lesson]

Model Context Protocol (MCP) permite a Copilot conectarse con herramientas y servicios externos. En este ejercicio conectarás el servidor MCP de Playwright para que Copilot pueda controlar un navegador y comprobar la funcionalidad.

## Qué es MCP

[Model Context Protocol][mcp] proporciona a los agentes una forma segura de comunicarse con herramientas externas. Un servidor MCP actúa como puente entre el agente y esas herramientas.

Ejemplos comunes:

- **Servidor MCP de GitHub** para repositorios, incidencias y solicitudes de incorporación de cambios.
- **Servidor MCP de Playwright** para automatización del navegador.

> [!CAUTION]
> Revisa el origen y el publicador de cualquier servidor MCP antes de utilizarlo y considera sus permisos y riesgos de seguridad.

## Configurar Playwright MCP

1. Abre el panel de Copilot Chat.
2. Selecciona **Configure Tools** o el control equivalente.
3. Añade un servidor MCP con el comando:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

4. Confirma el servidor y autoriza su uso.

Si Playwright MCP ya está configurado, omite los pasos de instalación.

## Pedir a Copilot que explore la funcionalidad

Envía una indicación como:

```plaintext
Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
```

Observa cómo Copilot navega por el sitio, selecciona filtros, combina categorías y revisa los resultados vacíos. Lee el informe y compara las pruebas reales con los requisitos.

Copilot debe iniciar el servidor, utilizar el navegador, detener el servidor y presentar los resultados.

## Resumen y pasos siguientes

Has conectado Playwright MCP y utilizado herramientas externas para comprobar una funcionalidad en un navegador real. A continuación, crearás y utilizarás [agentes personalizados][next-lesson].

## Recursos

- [Servidores MCP en Visual Studio Code][vscode-mcp]
- [Servidor MCP de Playwright][playwright-mcp]
- [Servidor MCP de GitHub][github-mcp]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp]: https://modelcontextprotocol.io/
[vscode-mcp]: https://code.visualstudio.com/docs/copilot/chat/mcp-servers
[playwright-mcp]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
