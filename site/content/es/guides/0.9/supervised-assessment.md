---
title: "Organiza una evaluación supervisada"
description: "Recoge un PDF desde el curso, revisa la nota y los comentarios del asistente y envía la calificación del docente a Moodle."
translationKey: v09-supervised-assessment
weight: 370
needs: "Un [evaluador probado](/es/guides/0.9/evaluator/), permiso para publicarlo y un curso de prueba con un estudiante matriculado."
result: "Sabes qué ve el estudiante tras la revisión y si la nota llegó al libro de calificaciones del curso."
---

Con **Evaluación supervisada** decides cuándo ejecutar la evaluación, qué comentarios dar y cuándo enviar la nota. La propuesta del modelo permanece en privado hasta que revisas el trabajo y decides qué compartir.

## Antes de abrir el curso {#before}

- Pide a quien administra el campus que conecte la herramienta de actividades. Para devolver notas, habilita la calificación y permite que la herramienta externa envíe puntuaciones. Usa el mismo enlace de actividad para docentes y estudiantes.
- Prepara un [asistente publicado con una rúbrica](/es/guides/0.9/rubrics/). Comprueba el modelo y los permisos. La evaluación envía al modelo configurado el texto que extrae del PDF. Puede incluir nombres. Usa un servicio autorizado y elimina los datos personales innecesarios.
- Prueba todo el ejercicio en un curso de prueba con otra cuenta de estudiante.

## Docente · Configura la actividad {#setup}

1. Añade la herramienta externa de LAMB al curso, guarda y ábrela como docente. Elige la organización, **Evaluación supervisada** y un evaluador. Si la lista está vacía, revisa la organización seleccionada, la publicación del asistente, tus permisos y la rúbrica vinculada.
2. Escribe el título y el enunciado que leerá el alumnado. En este ejercicio pide el comando del tokenizador, el resultado y una explicación del recuento.
3. Elige dónde recibe el enunciado el evaluador. La opción recomendada lo añade a las instrucciones del evaluador. También puedes ponerlo antes de cada entrega. Aquí el asistente ya tiene el enunciado completo, así que elige la opción de no enviarlo. Revisa este ajuste en las actividades antiguas.
4. Elige entrega individual o en grupo. Para grupos, fija un máximo de 2 a 20 estudiantes. Indica el plazo en la zona horaria que se muestra, elige el idioma y guarda. La actividad avisa cuando ha vencido el plazo. Para impedir el acceso al vencer, configura también la disponibilidad en el campus.

{{< capture src="/es/guides/0.9/img/assessment-setup.png" alt="Ejercicio individual de tokenización con el enunciado ya incluido en el asistente y el plazo a las 17:00 en Madrid." caption="El docente ve la hora de Madrid. El mismo instante corresponde a las 11:00 en Bogotá el 21 de enero de 2029." details="#screenshots" >}}

## Prepara una entrega de prueba {#submit}

Facilita a la clase la [guía del estudiante para entregar un PDF](/es/guides/0.9/student-submission/). Explica qué datos identificativos deben omitir. Los nombres, teléfonos e identificadores del texto extraído pueden llegar al modelo. Revisa antes la [política de datos](/es/privacy/).

Para practicar la revisión, pide a un estudiante de prueba que entregue `tokens.pdf` con el texto `Output: 2` y nada más. Comprueba que ves el archivo en el panel docente. En trabajos de grupo revisa la lista de integrantes. Solo quien hizo la entrega puede sustituir el archivo.

## Docente · Revisa y guarda {#review}

1. Vuelve a abrir la actividad, marca la entrega y pulsa **Evaluación Automática**. Espera el resultado. Pulsa **Ver** para leer los comentarios del modelo y contrastarlos con el PDF original.
2. La [rúbrica de ejemplo](/es/guides/0.9/rubrics/#score) da **3/10** si solo hay resultado. Revisa cada criterio, incluidas las evidencias de las figuras que la extracción de texto haya omitido.
3. Pulsa **Editar Nota**, introduce la nota final de 0 a 10 y escribe el comentario para el estudiante. Pulsa **Guardar**. La revisión queda guardada en LAMB.

{{< capture src="/es/guides/0.9/img/assessment-review.png" alt="Entrega de Sam Costa con la nota de 3 y la petición de explicar el segundo token." caption="El comentario final es del docente. Revísalo antes de enviar la nota." details="#screenshots" >}}

## Docente · Devuelve la nota {#return}

Pulsa **Enviar Notas a Moodle**. Revisa el resultado de cada estudiante y comprueba el libro de calificaciones del curso. Con LTI 1.1, la actividad necesita un destino para las calificaciones. Con LTI 1.3, el campus debe permitir el servicio de calificaciones (AGS). El campus adapta la nota a la escala de la actividad. En otra prueba de Moodle, un **8,9/10** apareció como **89/100**.

**Estudiante.** Vuelve a entrar cuando el docente publique la nota. Verás la calificación confirmada y su comentario. Si la publicación sigue pendiente, consúltalo con el docente. El libro de calificaciones y la actividad pueden mostrar escalas distintas.

## Si algo falla {#help}

| Síntoma | Siguiente paso |
|---|---|
| El PDF no contiene texto legible | Exporta un PDF con texto, comprueba que puedes copiar una frase y sustituye el archivo. |
| Se ha interrumpido la consulta del estado | Pulsa **Consultar el estado de la evaluación** antes de iniciar otra. Si se perdió la conexión, la primera puede seguir en marcha. |
| La evaluación falla o no hay una nota válida | Revisa el PDF y la respuesta del modelo si está disponible. Comprueba el evaluador, la rúbrica y el proveedor. Corrige el problema antes de repetir o introduce una nota revisada a mano. |
| El campus no acepta la nota | Comprueba los permisos, entra desde el curso y pide a cada estudiante afectado que abra la actividad tras habilitar las calificaciones. Repite el envío y revisa el libro de calificaciones. |

## Sobre las capturas {#screenshots}

Capturas del 16 de diciembre de 2026 con la versión preliminar de LAMB 0.9 con chat nativo ([`d6c85bdf`](https://github.com/Lamb-Project/lamb/commit/d6c85bdf54a0f55811dae7ba26eebc3315758cd5)). Se usaron cuentas ficticias, un PDF real y un simulador local del modelo. El envío de notas se comprobó por separado con Moodle 4.5.
