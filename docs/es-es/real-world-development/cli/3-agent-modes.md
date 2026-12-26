---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Utiliza Plan para acordar un enfoque, Autopilot para crear el filtrado a partir de una incidencia y modo Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Empezamos añadiendo una pequeña funcionalidad al proyecto. Sin embargo, los cambios más amplios requieren un proceso más sólido. Por suerte, GitHub Copilot CLI está diseñado para trabajar con el flujo existente de una organización y garantizar que creamos las cosas adecuadas de la manera correcta. Esta es la primera de varias lecciones en las que seguirás un proceso habitual de desarrollo dirigido por agentes: comenzarás con una incidencia para generar una funcionalidad, garantizarás que el código sea válido y que la funcionalidad se comporte como se espera y, finalmente, la combinarás correctamente con el proyecto.

> [!NOTE]
> Utilizarás la misma conversación y rama mientras continúas con el flujo de trabajo de la funcionalidad. Normalmente tendrías ramas o solicitudes de incorporación de cambios distintas para los diferentes tipos de archivo con los que trabajaras, pero usaremos un atajo para centrarnos en los conceptos principales.

Para empezar, en esta lección:

- iniciarás una conversación nueva de Copilot desde una incidencia de GitHub;
- definirás los requisitos en modo Plan;
- implementarás la nueva funcionalidad con el modo Autopilot;
- revisarás el código;
- validarás manualmente la funcionalidad en un navegador reenviado.

A medida que continúes con esta funcionalidad, actualizarás las instrucciones del repositorio, personalizarás la habilidad existente `quality-checks`, añadirás validación mediante MCP, crearás un agente QA y abrirás la PR de la funcionalidad.

## Escenario

El catálogo de Tailspin Toys está creciendo y las visitas necesitan filtrar los juegos por categoría y editor. La incidencia de la lista de trabajo pendiente describe la funcionalidad, pero hay que acordar detalles como la combinación de categorías antes de programar. Utilizarás el modo Plan para resolver esas decisiones y, después, autorizarás una implementación acotada con Autopilot.

## Contexto

Introducir agentes de programación con IA en el flujo de desarrollo no cambia los principios fundamentales. ¡Si acaso, los hace todavía más importantes! La mayoría de los desarrolladores sigue un flujo similar a este:

1. Empezar desde una incidencia registrada que describe lo que hay que hacer.
2. Crear un plan de lo que debe desarrollarse.
3. Crear y revisar el código.
4. Ejecutar las pruebas para validar el código.
5. Validar manualmente la nueva funcionalidad.
6. Crear una solicitud de incorporación de cambios (PR).
7. Cuando el código se haya revisado y el proceso de integración continua haya tenido éxito, combinar el código.

> [!NOTE]
> Según el equipo y la organización, los detalles concretos variarán. Pero la mayoría serán una variante del flujo mencionado anteriormente.

Al ceñirte a este enfoque estándar, te aseguras de que el código generado por IA cumple los requisitos establecidos y pasa por el mismo proceso de revisión que el código escrito a mano.

## Modos de conversación

El **modo de conversación** controla el grado de autonomía del agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar entre modos:

- **Interactive**: tú y el agente trabajáis juntos. El agente propone cambios y espera tus indicaciones antes de continuar.
- **Plan**: el agente crea primero un plan y no puede editar archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma, escribe código, ejecuta pruebas e itera hasta que considera que la tarea está completa.

Empieza en modo Plan, revisa el plan y, después, utiliza Autopilot para implementarlo.

## Empezar desde la incidencia

Antes de comenzar el trabajo de filtrado, vuelve a tu Codespace y comprueba que el repositorio y el terminal están preparados.

1. Vuelve a tu Codespace. Si está detenido, reinícialo antes de continuar.
2. Confirma que la PR de valoraciones por estrellas está combinada.
3. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Actualiza `main` y crea una rama para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
7. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
8. Utiliza las teclas de dirección para destacar la incidencia titulada **Allow users to filter games by category and publisher**.
9. Pulsa <kbd>C</kbd> para añadir la incidencia a la indicación y volver a la pestaña **Session**.

Observa que la indicación comienza ahora por `#7` (o un número similar). El carácter `#` permite incorporar una incidencia o solicitud de incorporación de cambios (PR) de GitHub al contexto.

## Planificar la funcionalidad de filtrado

La planificación te ofrece la oportunidad de definir el enfoque que se seguirá para implementar una funcionalidad o realizar tareas antes de entregarla a Copilot. Siempre conviene dedicar un poco de tiempo a planificar las tareas complejas. Cambia a modo Plan y pide a Copilot que cree el plan.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar a modo Plan. Confirma que el indicador de modo situado debajo de la indicación muestra **Plan**.
2. Después de la referencia a la incidencia añadida en el paso anterior, introduce la indicación siguiente:

   ```plaintext
   Create a plan for implementing this feature.
   ```

¡Copilot comenzará a crear el plan! Primero explorará el proyecto y después determinará el mejor enfoque.

3. Durante el proceso, Copilot puede hacer preguntas sobre cómo debería funcionar el filtrado. Respóndelas según tus preferencias. ¡Aquí no hay respuestas incorrectas!
4. Cuando el plan esté completo, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandirlo.
5. Desplázate hacia arriba y hacia abajo para revisar el plan.
6. Pide a Copilot que revise cualquier parte del plan que no coincida con tus decisiones.

## Aprobar Autopilot

Con el plan escrito y revisado, ¡es el momento de implementarlo! Dejemos que Copilot haga su trabajo con Autopilot.

Autopilot permitirá a Copilot iterar sobre el problema hasta que considere que está completo.

1. Selecciona **Accept plan and build on autopilot (recommended)** o la opción con una etiqueta similar de tu versión instalada.
2. Confirma que el indicador de modo situado debajo de la indicación muestra **Autopilot**.
3. Observa cómo Copilot itera sobre el plan establecido, genera código y ejecuta pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato, así que revisa primero el plan. Si Copilot informa de dependencias ausentes o de un conflicto de puerto, resuelve el problema de configuración antes de dar las comprobaciones por finalizadas.

## Revisar y comprobar la implementación

Cuando se haya generado el código, debe revisarse antes de combinarlo, igual que cualquier otro código. Revisemos el código y ejecutemos el sitio para asegurarnos de que todo tiene buen aspecto.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en modo Interactive. Confirma que el indicador de modo ya no muestra **Plan** ni **Autopilot**.
2. Introduce `/diff` e inspecciona la implementación del filtrado y las pruebas.
3. Compara el resultado con la incidencia y las decisiones que tomaste durante la planificación.
4. Cuando hayas revisado el código, pulsa <kbd>Esc</kbd> para salir de la vista de diferencias.
5. Revisa la salida de las comprobaciones del proyecto y pide a Copilot que resuelva los errores.

## Explorar la nueva funcionalidad

Bien, el código tiene buen aspecto, pero ¿funciona? Iniciemos la aplicación como hicimos antes y abramos el sitio mediante el puerto reenviado de Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba el filtrado por categoría, el filtrado por editor y las combinaciones acordadas en el plan.
4. Confirma que el restablecimiento y el comportamiento ante resultados vacíos coinciden con la incidencia y tus decisiones.
5. Vuelve a tu Codespace y pide a Copilot que detenga el servidor de desarrollo iniciado.

## Resumen y pasos siguientes

Has utilizado distintos modos de conversación para crear y revisar una funcionalidad. En esta lección:

- has iniciado una conversación nueva de Copilot desde una incidencia de GitHub;
- has definido los requisitos en modo Plan;
- has implementado la nueva funcionalidad con el modo Autopilot;
- has revisado el código;
- has validado manualmente la funcionalidad en un navegador reenviado.

A continuación, profundizaremos un poco más en cómo se genera el código y nos aseguraremos de que sigue las prácticas documentadas mediante el [uso de instrucciones personalizadas][next-lesson].

## Recursos

- [Autopilot en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
