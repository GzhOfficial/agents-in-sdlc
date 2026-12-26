---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Agentes personalizados][previous-lesson]

Las sesiones de agentes pueden requerir supervisión mientras trabajan. En VS Code puedes revisar sus cambios, detener tareas, proporcionar indicaciones nuevas y decidir qué modificaciones aceptar.

En esta lección:

- supervisarás una sesión activa;
- revisarás los cambios realizados por el agente;
- dirigirás el trabajo con una indicación adicional;
- iterarás hasta que la solución sea aceptable.

## Revisar una sesión activa

1. Abre Copilot Chat y selecciona la sesión del agente de accesibilidad.
2. Observa el progreso, el plan y las herramientas que utiliza.
3. Cuando termine un paso, revisa su resultado antes de continuar.
4. Si necesita tu aprobación para ejecutar una herramienta o un comando, lee la solicitud y autorízala solo si corresponde.

## Seguir el trabajo

Revisa los archivos modificados y concentra la atención en:

- los controles de alternancia entre modos;
- el almacenamiento de preferencias;
- los estilos de alto contraste y modo claro;
- las etiquetas ARIA;
- la navegación mediante teclado;
- las pruebas nuevas o modificadas.

Si el agente ha creado cambios poco claros o incompletos, usa una indicación específica:

```plaintext
Add a light mode toggle alongside the high contrast mode. Preserve the user's selected mode in local storage and ensure both controls use accessible labels and keyboard navigation.
```

## Iterar sobre las solicitudes de incorporación de cambios

Si Copilot trabaja desde una solicitud de incorporación de cambios, puedes solicitar cambios mediante comentarios:

1. Añade un comentario en la PR o en una línea concreta.
2. Etiqueta **@copilot** y describe el cambio esperado.
3. Espera a que Copilot cree una nueva sesión y aplique modificaciones.
4. Revisa las diferencias y ejecuta las comprobaciones.

## Aplicar el mismo proceso en otros ámbitos

Este flujo funciona para refactorizaciones, pruebas, documentación y migraciones:

- delimita bien la tarea;
- proporciona criterios de aceptación;
- supervisa el progreso;
- revisa cambios y pruebas;
- pide correcciones cuando sean necesarias.

## Resumen

Has supervisado una sesión de agente, revisado sus cambios y dirigido su trabajo mediante comentarios e indicaciones. Esta práctica permite mantener el control humano sobre el trabajo generado por IA.

## Recursos

- [Gestionar sesiones de Copilot Chat][chat-sessions]
- [Solicitar cambios a Copilot en una PR][copilot-pr]

[previous-lesson]: ../4-custom-agents/
[chat-sessions]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[copilot-pr]: https://docs.github.com/copilot/using-github-copilot/code-review/using-copilot-code-review
