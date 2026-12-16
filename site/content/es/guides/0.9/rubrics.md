---
title: "Prepara una rúbrica para una evaluación supervisada"
description: "Define dos criterios, comprueba una nota a mano y vincula la rúbrica al asistente que revisará el PDF."
translationKey: v09-rubrics
weight: 350
needs: "Un enunciado y ejemplos de trabajos que merezcan notas distintas."
result: "Puedes calcular una nota de ejemplo a mano y explicar cuánto aporta cada criterio."
---

**Avance de LAMB 0.9 · Profesorado.** En este ejercicio el alumnado ejecuta un tokenizador y entrega el comando, el resultado y una explicación del recuento de tokens. Un informe con solo el resultado merece parte de la puntuación. Decide cuánta antes de configurar el asistente.

## 1. Describe lo que esperas encontrar {#create}

1. En Creator, abre **Fuentes de Conocimiento → Rúbricas → Crear Rúbrica**. Escribe el título `Tokenizer_Lab`, una descripción breve, la asignatura y el nivel educativo.
2. Elige **Puntos** y fija la **Puntuación Máxima** en **2**. Usaremos tres niveles por criterio, del 0 al 2. La actividad mostrará la nota global sobre 10.
3. Escribe el primer criterio, Evidencias, con un peso de **60**. Añade una descripción. Para cada nivel indica los puntos, la etiqueta y qué debe aparecer en la entrega. Usa **Añadir Nivel** o quita la fila sobrante con su aspa hasta tener tres niveles.

{{< capture src="/es/guides/0.9/img/rubric-create.png" alt="Criterio de evidencias con peso de 60 y niveles editables de 2, 1 y 0 puntos." caption="El nivel inferior vale cero. Descríbelo también." details="#screenshots" >}}

4. Pulsa **Añadir Criterio**, escribe Explicación y asígnale un peso de **40**. Usa las mismas etiquetas y puntuaciones. Comprueba que los pesos suman el **100 %**, guarda y vuelve a abrir la rúbrica en **Mis Rúbricas**.

| Criterio | Completo (2) | Parcial (1) | Ausente (0) |
|---|---|---|---|
| Evidencias · 60 % | Comando y resultado | Solo el resultado | Sin resultado |
| Explicación · 40 % | Justifica el recuento con un ejemplo | Describe el recuento | No lo explica |

{{< capture src="/es/guides/0.9/img/rubric-example.png" alt="Tabla guardada con un 60 % para las evidencias y un 40 % para la explicación." caption="Lee cada fila. ¿Podrían dos docentes distinguir un nivel del siguiente?" details="#screenshots" >}}

## 2. Comprueba la nota a mano {#score}

Una estudiante entrega un PDF que solo dice `Output: 2`. Obtiene **1 de 2** en evidencias y **0 de 2** en explicación. Sobre diez, `10 × (0,60 × 1/2 + 0,40 × 0/2) = 3`. Una respuesta completa podría mostrar `tokenize "fish!"`, el resultado `2` y explicar que este tokenizador cuenta el signo de exclamación como un token aparte.

Usa el **3/10** para contrastar la propuesta. El modelo interpreta la rúbrica y propone una nota. Te corresponde comprobar tanto las evidencias como el cálculo.

## 3. Edita o conserva otra versión {#edit}

Abre una rúbrica tuya, pulsa **Editar** y haz clic en una celda. Pulsa Intro en un campo corto o Ctrl+Intro (⌘+Intro en Mac) en una descripción. Esc cancela el cambio de la celda. Antes de guardar puedes **Deshacer** y **Rehacer**. Corrige los campos marcados y elige **Actualizar rúbrica**. Para conservar el original para otro curso, selecciona **Guardar como nueva rúbrica** y dale otro título.

## 4. Selecciónala al crear un asistente {#select}

1. Crea un asistente, por ejemplo `tokenizer_lab`. Elige un modelo autorizado por tu institución. En **Modo Avanzado → Procesador RAG**, selecciona **Rubric Rag** (`rubric_rag`) al crearlo. Si el procesador de un asistente ya creado está bloqueado, crea uno nuevo.
2. En **Selecciona una rúbrica**, busca `Tokenizer_Lab` y marca su fila. Comprueba el título seleccionado. Usa **Markdown** para una tabla o JSON para datos estructurados. Deja la plantilla fija `{user_input}` como está.

{{< capture src="/es/guides/0.9/img/rubric-selection.png" alt="Tokenizer_Lab seleccionada en el asistente con el formato Markdown." caption="El buscador filtra las opciones. Marca el botón de la fila para elegir la rúbrica." details="#screenshots" >}}

3. Escribe la tarea y la regla para la falta de evidencias en las instrucciones del sistema. Por ejemplo, «Evalúa un informe sobre un tokenizador. Debe incluir el comando, el resultado y una explicación del recuento. Sin resultado, asigna cero en evidencias. Comenta cada criterio y da una nota sobre diez».
4. Guarda, vuelve a abrir el asistente y comprueba la rúbrica. Pruébalo con la respuesta breve anterior, una completa y otra ajena al tema. Revisa la explicación y la nota de cada una.
5. [Publica el asistente](/es/guides/0.9/publishing/). Si otro docente va a configurar el curso, comparte el asistente con esa persona siguiendo las normas de tu organización. Comprueba que lo puede seleccionar desde la actividad.

Continúa con [Evaluación supervisada](/es/guides/0.9/supervised-assessment/) para entregar el PDF de ejemplo, revisar la propuesta y enviar una nota a Moodle.

## Sobre las capturas {#screenshots}

Capturas del 16 de diciembre de 2026 con la versión preliminar de LAMB 0.9 con chat nativo ([`d6c85bdf`](https://github.com/Lamb-Project/lamb/commit/d6c85bdf54a0f55811dae7ba26eebc3315758cd5)). El material del ejercicio es ficticio y se ha mantenido en inglés en las capturas. El modelo de la demostración es un simulador local.
