---
title: "Lección 8 - Crea y fusiona el PR de la funcionalidad"
description: "Revisa juntos los filtros, las instrucciones, la actualización de la skill, el perfil de QA y las pruebas; después crea un PR y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación de los filtros, las actualizaciones de las instrucciones, la skill modificada, el perfil de control de calidad (QA) y las pruebas están guardados en una rama. Es el momento de revisarlos juntos y abrir un pull request. Tú mismo fusionaste el pull request (PR) de la valoración por estrellas; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> En condiciones normales, dividiríamos la funcionalidad, las actualizaciones de las instrucciones, la modificación de la skill y el agente de QA en varios PR. Para agilizar el taller, has mantenido todo el trabajo de filtrado y control de calidad en una conversación y una rama, y lo incluirás en un solo PR.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de una fusión.
- inspeccionarás todos los cambios de la funcionalidad y las pruebas de verificación.
- crearás el PR del filtrado.
- activarás Agent Merge solo después de revisar los cambios y confirmarás que el PR se ha fusionado.

## Escenario

Durante el flujo de trabajo de filtrado, usaste Copilot para planificar, implementar y verificar una funcionalidad. Ahora Tailspin Toys quiere automatizar el trabajo restante del PR, sin quitar al desarrollador el control de la autorización para fusionarlo.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante para incorporar un pull request. Cuando lo activas, Copilot resuelve los bloqueos del PR —por ejemplo, corrige errores en las comprobaciones de integración continua (CI), responde a comentarios de revisión y vuelve a basar la rama cuando es necesario— y, después, activa la fusión automática de GitHub si el repositorio lo permite.

Hasta ahora seleccionabas **Merge pull request** manualmente. Agent Merge puede encargarse de ese proceso. Antes de activarlo, revisa el trabajo y confirma que está listo.

## Usa Agent Merge para administrar el PR

Ya has creado el código. Revísalo, crea el PR y deja que Agent Merge se encargue del resto del proceso.

1. Vuelve a tu Codespace.
2. Abre el cuadro de diálogo del agente con `/agent`.
3. Selecciona **Default** en la lista de opciones y pulsa <kbd>Enter</kbd>.
4. Crea un PR nuevo con el comando `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua del PR. Cuando todo se complete correctamente, lo fusionará.
7. Confirma que Copilot muestre un mensaje parecido a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no omite las aprobaciones obligatorias, la protección de ramas, las colas de fusión, la configuración del repositorio ni los permisos que falten. Si el proceso se bloquea, revisa el motivo indicado y completa manualmente la fusión revisada cuando la configuración del repositorio lo permita.

## Resumen y próximos pasos

Has automatizado varias partes del proceso de desarrollo: la generación de código, sus pruebas y validación y, ahora, el proceso del pull request. En esta lección:

- aprendiste qué es Agent Merge y cómo automatiza el ciclo de vida de una fusión.
- inspeccionaste todos los cambios de la funcionalidad y las pruebas de verificación.
- creaste el PR de filtrado.
- activaste Agent Merge solo después de revisar los cambios y confirmaste que el PR se había fusionado.

A continuación, [explorarás otros comandos de barra diagonal útiles de Copilot CLI][next-lesson] para administrar el contexto y los modelos, compartir sesiones y delegar tareas opcionalmente a la nube.

## Recursos

- [Administrar pull requests con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
