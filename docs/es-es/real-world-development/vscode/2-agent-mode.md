---
title: "Ejercicio 2: Añadir funcionalidad con el modo de agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso una actualización sencilla suele requerir cambios en varios archivos y tareas como ejecutar pruebas. Como desarrollador, normalmente tienes que localizar los archivos, hacer cambios, ejecutar pruebas, depurar y averiguar qué archivo se te ha pasado. El proceso puede alargarse.

El modo de agente de Copilot está diseñado para trabajar con más autonomía desde el IDE. Se comporta de forma parecida a un desarrollador: explora la estructura del proyecto, hace los cambios necesarios, ejecuta tareas como pruebas y corrige automáticamente los problemas que encuentra. En este ejercicio usarás el modo de agente para añadir funcionalidad al sitio.

> [!NOTE]
> Aunque sus nombres se parecen, el modo de agente y el agente en la nube ofrecen experiencias distintas. El modo de agente trabaja en el IDE para que puedas interactuar y recibir respuestas rápidamente. El agente en la nube trabaja de forma asíncrona, como un miembro del equipo, y se comunica contigo mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás cómo el modo de agente:

- explora el proyecto, identifica archivos relevantes y coordina cambios.
- implementa funcionalidades en la interfaz y la capa de datos.
- permite revisar los cambios y las pruebas antes de combinarlos en el código base.

## Escenario

A medida que crece la lista de juegos, quieres permitir que se filtren por categoría y editor. En el ejercicio anterior añadiste una función auxiliar para obtener editores; ahora completarás con el modo de agente el trabajo de la capa de datos, la interfaz y las pruebas.

## Ejecutar el sitio web Tailspin Toys

Antes de hacer cambios, explora el sitio para conocer sus funciones actuales.

El sitio web es una plataforma de financiación colectiva para juegos de mesa con temática de desarrollo. Permite mostrar una lista de juegos y sus detalles. Es una sola aplicación Astro que genera páginas HTML estáticas durante la compilación. Las páginas consultan directamente una base de datos SQLite local desde el frontmatter mediante Drizzle ORM; no hay una API de backend separada ni un marco de trabajo de interfaz en el cliente. Las funciones reutilizables de acceso a datos están en `src/lib/`, y la interactividad se implementa con pequeños elementos `<script>` de Astro que usan las API DOM estándar.

### Iniciar el sitio web

La tarea `npm run dev` inicia el servidor de desarrollo de Astro. Para ejecutarla en el Codespace:

1. Vuelve al Codespace. Deberías estar en `main` después del ejercicio anterior.
2. Abre un terminal con <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crea una rama para el filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicia el sitio web:

   ```bash
   npm run dev
   ```

   Cuando el servidor de Astro esté listo, aparecerá un mensaje parecido a este:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Si aparece un cuadro de diálogo para abrir `http://localhost:4321` en el navegador, ciérralo seleccionando **x**.

5. Abre el sitio manteniendo pulsada la tecla <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y seleccionando la dirección `http://localhost:4321` en el terminal.

> [!NOTE]
> En un Codespace, al seleccionar el enlace localhost desde el terminal se te redirigirá a `https://<your-codespace-name>-4321.app.github.dev/`. Es un túnel privado al servidor web del Codespace.

### Explorar el sitio web

Cuando el sitio esté en marcha, explora sus funciones principales:

- **Página principal**: muestra una lista de juegos de mesa con títulos, imágenes y descripciones.
- **Página de detalles del juego**: al seleccionar un juego, se abre una página con más información, como el título, la descripción, el editor y la categoría.

## Explorar el backlog con Copilot

> [!TIP]
> **Abrir Copilot Chat**
>
> Antes de continuar, vuelve al Codespace, abre el panel Copilot Chat y selecciona **New Chat** para iniciar una conversación nueva. El modo y el modelo varían según el ejercicio; cada paso lo indicará cuando sea necesario.

La primera versión del sitio funciona, pero queremos ampliarla. Empieza por revisar el backlog, que se creó automáticamente al configurar el proyecto desde la plantilla. Pide a GitHub Copilot que muestre las incidencias.

1. En el selector de agentes de la vista Chat, selecciona **Agent**. El agente planifica e implementa cambios en varios archivos, ejecuta comandos de terminal e invoca herramientas.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** en la lista de modelos.

> [!CAUTION]
> Los autores de este taller no muestran preferencia por un modelo concreto. Se usó Claude Sonnet 4.5 al prepararlo para que las sugerencias fueran relativamente coherentes. Como los modelos de lenguaje son probabilísticos, es normal que tus resultados sean distintos.

> [!NOTE]
> Debido a la naturaleza probabilística de los modelos de lenguaje, Copilot puede usar un comando MCP distinto y aun así completar la tarea.

3. Envía a Copilot este mensaje:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para ejecutar el comando que enumera las incidencias.
5. Revisa la lista generada.

Copilot también habrá priorizado los elementos según su utilidad para quienes usan el sitio.

## Revisar los archivos de instrucciones

Antes de pedir al agente que genere código, revisa el archivo de instrucciones que proporciona contexto. Usarás el archivo de [interfaz de usuario (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md), que explica cómo añadir funcionalidades al sitio.

1. En el Codespace, abre `.github/instructions/ui.instructions.md`.
2. Observa la orientación general, que incluye:
   - una descripción de la arquitectura.
   - principios de diseño de componentes, capacidad de prueba y accesibilidad.
   - enlaces a instrucciones para distintos tipos de archivo, como Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Los archivos de instrucciones pueden enlazar otros archivos de instrucciones y archivos del proyecto. Las rutas son relativas al archivo que contiene el enlace, lo que permite reutilizar orientación y ejemplos, y dividir instrucciones complejas en archivos más pequeños.

## Implementar el filtrado

Para completar el filtrado, hay que hacer al menos tres cambios:

- añadir o mejorar la lógica de filtrado en la capa de datos (`src/lib/`).
- añadir o actualizar las pruebas del comportamiento de filtrado.
- actualizar la página de la lista de juegos para añadir la interfaz de filtrado.

Además, las pruebas deben completarse correctamente antes de combinar los cambios. El modo de agente puede encargarse de estas tareas.

1. Continúa en la conversación actual o selecciona **New Chat** para iniciar otra.
2. Selecciona **Add Context**, **Instructions** y **ui**.

   ![Ejemplo de selección del archivo de instrucciones de interfaz](../../../_images/ex3-select-instructions-file.png)

3. Confirma que **Agent** sigue seleccionado en el selector de agentes.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)

4. Confirma que sigue seleccionado **Claude Sonnet 4.5**.
5. Pide a Copilot que implemente la funcionalidad de la incidencia relacionada:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot explora el proyecto y localiza los archivos de la capa de datos, la interfaz y las pruebas. Después, modificará los archivos y ejecutará las pruebas.

   ![Copilot explora los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot explorará el proyecto, modificará archivos y ejecutará pruebas. El proceso puede tardar unos minutos. Mientras trabaja, pueden aparecer los botones **Keep** y **Undo** en el editor. No tienes que seleccionarlos hasta que termine.

7. Cuando Copilot lo solicite, selecciona **Continue** para ejecutar las pruebas.

   ![Copilot Chat solicita confirmación para ejecutar pruebas](../../../_images/ex3-agent-mode-run-tests.png)

8. Puede haber pausas e incluso fallos de pruebas durante el proceso. Copilot alternará entre generar código y ejecutar pruebas hasta terminar y no detectar errores.

   ![Sesión completa de Copilot Agent Mode en Chat](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Explora el código generado para detectar posibles problemas.

> [!CAUTION]
> Revisa siempre el código que genera Copilot o cualquier otra herramienta de IA.

10. Vuelve al navegador donde está abierto el sitio y explora la nueva funcionalidad.
11. Cuando hayas comprobado que funciona y revisado el código, selecciona **Keep** en la ventana Copilot Chat.

## Resumen y próximos pasos

Has usado el modo de agente de GitHub Copilot para añadir funciones al sitio Tailspin Toys. Has aprendido cómo:

- implementar funciones en la interfaz y la capa de datos.
- explorar el proyecto, identificar archivos y coordinar cambios.
- revisar los cambios y las pruebas antes de combinarlos.

A continuación, [probarás la funcionalidad con el servidor Playwright MCP][next-lesson] y abrirás una solicitud de incorporación de cambios.

### Ejercicio de exploración opcional: implementar paginación

A medida que crezca la lista de juegos, será necesario añadir paginación. Usa lo aprendido para pedir a Copilot que actualice el sitio. Ten en cuenta lo siguiente:

- sigue las prácticas existentes, incluidos los archivos de instrucciones.
- decide cómo debería funcionar la paginación y si el usuario puede elegir el tamaño de página.
- proporciona a Copilot la orientación necesaria para generar la implementación que quieres.
- puede que tengas que iterar, pedir cambios y proporcionar contexto adicional. Es lo habitual al trabajar con Copilot.

## Recursos

- [Copilot ask, edit y agent: para qué sirven y cuándo usarlos][choose-mode]
- [Modo de agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
