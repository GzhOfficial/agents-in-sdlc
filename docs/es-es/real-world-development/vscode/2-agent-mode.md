---
title: "Ejercicio 2 - Modo agente"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Instrucciones personalizadas][previous-lesson] · [Siguiente ejercicio: MCP y Playwright →][next-lesson]

El modo agente permite a Copilot trabajar en varias partes de un proyecto para completar una tarea. Puede explorar archivos, realizar cambios, ejecutar terminales y iterar sobre el resultado.

En esta lección:

- crearás una funcionalidad de filtrado desde una incidencia;
- utilizarás Copilot Chat en modo agente;
- revisarás el código y las pruebas;
- comprobarás la funcionalidad en un navegador.

## Escenario

El catálogo de Tailspin Toys necesita filtros por categoría y editor. La incidencia describe el comportamiento esperado, pero todavía hay detalles que acordar antes de escribir código.

## Abrir la incidencia

1. Abre GitHub en el navegador.
2. Selecciona la pestaña **Issues**.
3. Abre la incidencia **Allow users to filter games by category and publisher**.
4. Confirma los criterios de aceptación y las dudas sobre combinaciones de filtros.

## Crear una rama

Desde el terminal del codespace:

```bash
git checkout main
git pull
git checkout -b game-filters-vscode
```

## Usar Copilot Chat en modo agente

1. Abre Copilot Chat.
2. Selecciona **Agent**.
3. Envía una indicación que adjunte la incidencia y solicite la implementación:

   ```plaintext
   Implement the filtering feature described in issue #7. Update the UI, data access, and tests. Follow the repository instructions and explain the plan before making changes.
   ```

4. Revisa el plan propuesto antes de autorizar cambios grandes.
5. Observa cómo Copilot identifica los archivos, ejecuta pruebas y añade o actualiza código.

## Revisar los cambios

1. Abre la vista **Changes**.
2. Examina los cambios de interfaz, datos y pruebas.
3. Ejecuta las comprobaciones del proyecto:

   ```bash
   npm test
   npm run lint
   npm run check
   ```

4. Pide a Copilot que corrija los errores que encuentre.

## Comprobar la funcionalidad

1. Pide a Copilot que inicie la aplicación.
2. Abre el puerto reenviado por Codespaces.
3. Prueba el filtrado por categoría y editor.
4. Comprueba las combinaciones acordadas, el restablecimiento y el estado sin resultados.
5. Detén el servidor cuando termines.

## Resumen y pasos siguientes

Has utilizado el modo agente para crear y revisar una funcionalidad en varias capas del proyecto. A continuación, conectarás herramientas externas mediante [MCP y Playwright][next-lesson].

## Recursos

- [Modo agente de VS Code][agent-mode]
- [Copilot Chat][copilot-chat]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[copilot-chat]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
