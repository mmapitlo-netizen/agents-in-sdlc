---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Administración de agentes][previous-lesson] |
|:--|

## Revisa el trabajo

Durante este taller has trabajado con GitHub Copilot en varias tareas para mejorar la experiencia de usuario y añadir funciones. Le pediste que documentara el código, desarrollara una función de juegos relacionados y añadiera funciones de accesibilidad, incluidos controles para los modos de alto contraste y claro. Revisemos los cambios y, si hace falta, demos indicaciones a Copilot para mejorarlos.

### Escenario

Los fundamentos del diseño de software y DevOps no cambian con la IA generativa. Siempre debemos revisar el código generado y seguir nuestro proceso habitual de DevOps. Antes de activar la revisión para el resto del equipo, revisaremos las sugerencias de GitHub Copilot para la documentación, los juegos relacionados y la accesibilidad.

## Seguridad y agente GitHub Copilot en la nube

Como el agente en la nube trabaja de forma asíncrona y sin supervisión, cuenta con restricciones de seguridad para que el trabajo siga siendo seguro:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura **únicamente** a la rama que usa para sus cambios.
- El agente se ejecuta en GitHub Actions, dentro de un entorno independiente y efímero.
- Una persona debe aprobar los flujos de GitHub Actions antes de que se ejecuten.
- [El acceso a recursos externos está limitado de forma predeterminada](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluidos los servidores MCP.

## Revisa la documentación generada

Empezaremos con el primer pull request (PR) que generó el agente en la nube: añadir documentación al código. Usarás la interfaz habitual de PR de GitHub.com.

> [!NOTE]
> Al abrir el PR, puede que aparezca una advertencia indicando que un firewall ha bloqueado a GitHub Copilot. Es lo esperado: por defecto, Copilot tiene acceso limitado a recursos externos, incluidas las llamadas a servidores MCP externos. Si quieres, puedes [personalizar o desactivar el firewall del agente en la nube][agent-firewall].

1. Vuelve al repositorio en github.com.
2. Selecciona **Pull Requests** para abrir la lista de PR.
3. Abre el PR titulado algo parecido a **Add missing documentation**.

> [!NOTE]
> Si Copilot sigue trabajando, el PR incluirá la etiqueta **[WIP]**. Espera a que termine; puede tardar unos minutos.

4. Cuando el PR esté listo, selecciona **Files changed** y revisa los cambios.

    ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

5. Examina el código actualizado, que incluye los nuevos comentarios TSDoc y otros documentos. Los cambios concretos pueden variar. Comprueba los comentarios TSDoc, las convenciones de TypeScript y los comentarios de cabecera que proceden de los archivos de instrucciones que revisaste al principio del ejercicio 2.
6. Cuando hayas revisado los cambios, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
7. Busca un aviso de que hay flujos de trabajo pendientes de aprobación.
8. Si hay flujos pendientes, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Los flujos deberían aparecer en la sección de comprobaciones del PR. Si todo va bien, las comprobaciones del proyecto para la aplicación Astro se completarán correctamente; pueden tardar unos minutos.

## Pide cambios a GitHub Copilot

La colaboración con Copilot no es unidireccional. Puedes mencionarlo en comentarios del PR o en comentarios insertados en el código, igual que harías con otra persona del equipo. Copilot leerá el comentario e iniciará otra sesión para resolverlo. Como los resultados no son deterministas, no hay una frase única que debas usar. Por ejemplo, puedes pedirle que:

- añada a cada archivo de código una cabecera breve que describa su propósito.
- añada comentarios TSDoc a los archivos TypeScript y Astro.
- cree un README que describa la estructura de la aplicación Astro.

1. Añade un comentario que solicite un cambio en la documentación generada y menciona a **@copilot**. Puedes elegir una de las sugerencias anteriores o formular otra petición.
2. Selecciona **View Session** para observar el trabajo de Copilot. Verás que inicia una sesión nueva para realizar los cambios.
3. Para volver al PR, selecciona **Back to pull request**.

    ![Volver al pull request](../../../_images/ex7-back-to-pr.png)

4. Cuando Copilot termine, aparecerá un commit nuevo en el PR.
5. Abre la pestaña **Files changed** y revisa los cambios.

Puedes seguir iterando hasta que estés conforme. Después, marca el PR como listo para revisión y fusiónalo.

![Marcar el PR como listo para revisión](../../../_images/ex7-ready-for-review.png)

## Revisa la función de juegos relacionados

Vuelve al PR que Copilot creó para mostrar juegos relacionados en la página de detalles.

1. Abre el repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Abre el PR cuyo título se parezca a **Show related games on the game details page**.
4. Selecciona **Files changed** y revisa el código generado.
5. Cuando hayas terminado, vuelve a **Conversation** y desplázate hacia abajo.
6. Busca un aviso de que hay flujos de trabajo pendientes de aprobación.
7. Si los hay, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

8. Las comprobaciones aparecerán en el PR y deberían completarse correctamente para la aplicación Astro; pueden tardar unos minutos.
9. **Opcional:** cambia a esta rama en Codespaces para probar manualmente la función. Abre el terminal y ejecuta estos comandos; sustituye `<branch-name>` por la rama creada por Copilot, por ejemplo, **copilot/fix-8**:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot ha creado la función de juegos relacionados. Puedes seguir iterando y pedirle que ajuste, por ejemplo, cuántos juegos relacionados se muestran o que añada comentarios de cabecera y TSDoc (recuerda que esta tarea se asignó **antes** de actualizar las instrucciones personalizadas). Escribe un comentario nuevo en la pestaña **Conversation** y Copilot iniciará otra sesión.

## Revisa las funciones de accesibilidad

Por último, revisaremos las funciones de accesibilidad implementadas con el agente personalizado. El PR debería incluir el modo de alto contraste que asignaste en el ejercicio 3 y el modo claro que solicitaste desde mission control en el ejercicio 4.

1. Vuelve al repositorio en GitHub.com.
2. Selecciona **Pull Requests**.
3. Abre el PR cuyo título se parezca a **Add high contrast mode to website**.

> [!NOTE]
> Si Copilot sigue trabajando, el PR incluirá la etiqueta **[WIP]**. Espera a que termine; puede tardar unos minutos.

4. Selecciona **Files changed** y revisa el código.
5. Revisa la implementación, prestando atención a:
   - los controles de interfaz para alternar entre modos.
   - el uso del almacenamiento local para conservar las preferencias.
   - los cambios de CSS o estilos para los modos de alto contraste y claro.
   - los atributos de accesibilidad, como etiquetas ARIA y navegación con teclado.
   - el código JavaScript/TypeScript que gestiona el cambio de modo.
6. Cuando hayas terminado, vuelve a **Conversation** y desplázate hacia abajo.
7. Busca un aviso de que hay flujos de trabajo pendientes de aprobación.
8. Si los hay, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Las comprobaciones deberían aparecer en el PR y completarse correctamente; pueden tardar unos minutos.
10. **Opcional:** cambia a la rama del PR en Codespaces para probar las funciones de accesibilidad. Abre el terminal y ejecuta lo siguiente, sustituyendo `<branch-name>` por el nombre de la rama creada por Copilot:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Después, inicia la aplicación y prueba en el navegador los controles de modo claro y de alto contraste. Confirma que funcionen y que las preferencias se conserven tras volver a cargar la página.

Observa cómo el agente personalizado de accesibilidad ayudó a Copilot a implementar las funciones siguiendo buenas prácticas. Si detectas problemas de accesibilidad o posibles mejoras, menciona a **@copilot** en un comentario y solicita cambios como hiciste con los otros PR.

## Ejercicio opcional: sigue delegando

El agente en la nube es útil para asignar elementos reales del trabajo pendiente y ocuparte de otra cosa mientras trabaja. Para practicar, crea más incidencias y asígnaselas a Copilot. Por ejemplo:

- crear un formulario para mostrar interés en una página de detalles del juego.
- implementar la paginación en la página de la lista de juegos.
- añadir validación de entradas y gestión de errores a las funciones de acceso a datos.

## Resumen

Has completado el itinerario del agente en la nube. En estas lecciones:

- **Revisaste los archivos de instrucciones personalizados del repositorio** para reconocer su efecto en el trabajo del agente.
- **Asignaste incidencias al agente Copilot en la nube** y observaste cómo preparaba el entorno, planificaba y trabajaba de forma asíncrona.
- **Creaste y usaste un agente personalizado** para la accesibilidad y añadiste controles para los modos de alto contraste y claro.
- **Usaste la página de agentes de Copilot como mission control** para supervisar y guiar la sesión de accesibilidad.
- **Revisaste e iteraste sobre los pull requests del agente**, mencionando a `@copilot` para solicitar cambios y aprobando los flujos de trabajo.

## Revisión y próximos pasos

Has terminado el itinerario del agente en la nube. Si quieres seguir explorando, los otros itinerarios complementan lo que has practicado:

- 🖥️ **[Itinerario de VS Code](../../vscode/)**: explora el modo de agente de Copilot Chat y la integración con MCP desde el IDE.
- 💻 **[Itinerario de CLI](../../cli/)**: entrega desde el terminal dos cambios revisados con los modos Plan y Autopilot, skills, un agente de QA personalizado, Playwright MCP, Agent Merge y la opción de delegar al agente en la nube con `/delegate`.

En tu propio repositorio, también puedes:

- asignar al agente una incidencia de refactorización o cobertura de pruebas.
- crear un agente personalizado para otro ámbito.
- configurar `copilot-setup-steps.yml` para otra pila tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas para el flujo de configuración del agente][cloud-agent-best-practices]
- [Configurar el firewall del agente en la nube][agent-firewall]

---

| [← Lección anterior: Administración de agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
