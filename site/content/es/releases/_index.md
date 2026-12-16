---
title: Notas de versión
description: Qué ha cambiado en cada versión de LAMB, por qué ha cambiado y qué tiene que hacer una instalación al respecto.
translationKey: releases
weight: 9
---

Estas páginas recogen lo que añade y cambia cada versión de LAMB, el motivo de cada cambio y lo que tiene que hacer un administrador al actualizar. Se han escrito contrastándolas con el código: cada entrada indica la incidencia pública o el lugar del código fuente donde se puede comprobar.

| Versión | Estado a 16 de diciembre de 2026 | Notas |
|---|---|---|
| **0.9** | Versión preliminar en `dev`, revisión `d6c85bdf`. | [Chat integrado, equipos, blocs de notas, LTI 1.3 y evaluación](/es/releases/0.9/) |
| **0.8** | Etiquetada como `v0.8` el 11 de noviembre de 2026. | [Novedades de LAMB 0.8](/es/releases/0.8/): actividades de curso como módulos, evaluación de archivos, LLM access. [Código fuente en la etiqueta](https://github.com/Lamb-Project/lamb/tree/v0.8) |
| **0.7** | Etiquetada como `v0.7` el 20 de octubre de 2026. | [Novedades de LAMB 0.7](/es/releases/0.7/): LAMB LEGATUS, la conexión con Moodle, acceso de soporte, claves de API de creador. [Código fuente en la etiqueta](https://github.com/Lamb-Project/lamb/tree/v0.7) |

## Si vienes de la 0.7 {#coming-from-07}

Una instalación que pasa de la 0.7 a la 0.9 recibe juntos los cambios de la 0.8 y los de la 0.9, porque la 0.9 está construida sobre la 0.8. Lee las dos páginas. La versión corta:

- **En 0.9 el chat se ejecuta en LAMB.** Revisa el [procedimiento de conversión](/es/guides/0.9/installation/#upgrade) antes de sustituir el servicio anterior.
- Según la institución, las [actividades del curso](/es/guides/0.9/publishing/) pueden incluir chat, evaluación supervisada, acceso a modelos y un taller de RAG en equipo.
- **Restaura primero una copia en un entorno aislado.** Verifica los accesos, el historial de conversaciones, los archivos y las notas en la copia.
- **Cambia un comportamiento para las conversaciones en curso.** A partir de la 0.9, una conversación conserva el prompt del sistema con el que empezó. Consulta las [notas de actualización](/es/releases/0.9/#upgrade-notes) antes de elegir el día.
- **Administración.** Comprueba el [registro LTI](/es/guides/0.9/lti/), los [códigos de Creator](/es/guides/0.9/creator-codes/) y los servicios opcionales como el [acceso a modelos](/es/guides/0.9/llm-access/).

## Cómo leer el estado {#status}

Una **versión candidata** es una versión en pruebas. Funciona en la instancia de desarrollo del proyecto y todavía puede cambiar antes de que se etiquete. Una versión **etiquetada** es la que se espera que ejecuten las instalaciones. La etiqueta de la esquina superior izquierda de LAMB Creator muestra la versión que ejecuta una instalación, y lo que ve un docente depende además de lo que la organización haya habilitado. Consulta [Versiones y disponibilidad de funcionalidades](/es/availability/).

Elige las guías ilustradas de [0.8](/es/guides/0.8/) o de la [versión preliminar 0.9](/es/guides/0.9/).
