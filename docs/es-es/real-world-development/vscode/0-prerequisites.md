---
title: "Ejercicio 0: Requisitos previos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de empezar los ejercicios de VS Code, prepara el entorno. Crearás tu propia copia del repositorio Tailspin Toys, iniciarás un [codespace][codespaces] y confirmarás que GitHub Copilot Chat está disponible en el editor.

## Configurar el repositorio del laboratorio

Para crear una copia del repositorio con el código que utilizarás, crearás una instancia a partir de la [plantilla][template-repository]. Contendrá todos los archivos necesarios.

1. En una ventana nueva del navegador, abre la [plantilla de Tailspin Toys][tailspin-template].
2. Crea tu copia seleccionando **Use this template** y, después, **Create a new repository**.

    ![Botón Use this template](../../../_images/ex0-use-template.png)

3. Si participas en un evento dirigido por GitHub o Microsoft, sigue las instrucciones de las personas mentoras. En caso contrario, crea el repositorio en una organización en la que tengas acceso a GitHub Copilot.

    ![Configuración del repositorio creado a partir de la plantilla](../../../_images/ex0-repository-settings.png)

4. Anota la ruta que has creado (**organization-or-user-name/repository-name**), porque la necesitarás más adelante.

> [!NOTE]
> **La lista de trabajo pendiente está preparada**
>
> Al crear el repositorio a partir de la plantilla, se crea automáticamente una lista de incidencias de GitHub. Trabajarás a partir de ellas durante el taller.

## Crear un codespace

[GitHub Codespaces][codespaces] es un entorno de desarrollo basado en la nube que permite escribir, ejecutar y depurar código desde el navegador.

1. Abre el repositorio recién creado.
2. Selecciona el botón verde **Code**.

    ![Seleccionar el botón Code](../../../_images/ex0-code-button.png)

3. Selecciona **Codespaces** y el botón **+** para crear un Codespace.

    ![Crear un codespace nuevo](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> Volverás a este codespace en ejercicios posteriores. De momento, déjalo abierto en una pestaña.

> [!NOTE]
> Este taller está preparado para ejecutarse dentro de un codespace o de un [contenedor de desarrollo][dev-containers] local. Si prefieres trabajar localmente, abre el repositorio clonado en VS Code y selecciona **Reopen in Container** cuando aparezca.

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## Utilizar GitHub Copilot Chat y el modo agente

Para usar el modo agente de GitHub Copilot Chat, necesitas tener instalada la extensión GitHub Copilot Chat. Esto ya debería estar resuelto si usas un GitHub Codespace.

> [!TIP]
> Si no tienes la extensión, puedes [instalarla desde el Marketplace de Visual Studio Code][copilot-chat-extension]. También puedes abrir la vista Extensions, buscar **GitHub Copilot Chat** y seleccionar **Install**.

Después de instalar la extensión, es posible que tengas que autenticarte con tu cuenta de GitHub.

1. Vuelve a tu codespace.
2. Si no ves Copilot Chat a la derecha del editor, selecciona el icono **Copilot Chat** en la parte superior.
3. Escribe «Hello world» en la ventana de Copilot Chat y pulsa Enter.
4. Si todavía no has iniciado sesión, sigue las instrucciones para autenticarte.

    ![Ejemplo de indicación de autenticación de Copilot Chat](../../../_images/ex1-copilot-authentication.png)

5. Cuando termine la autenticación, debería aparecer la ventana de Copilot Chat.

## Resumen

¡Enhorabuena! Has creado una copia del repositorio del laboratorio y has iniciado tu codespace.

## Siguiente paso

Vamos a poner a trabajar a Copilot. Continúa con [el ejercicio 1: Instrucciones personalizadas][next-lesson], donde aprenderás a comunicarle las convenciones del proyecto.

## Recursos

- [Información general sobre GitHub Codespaces][codespaces]
- [Crear un repositorio a partir de una plantilla][template-repository]
- [Primeros pasos con Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
