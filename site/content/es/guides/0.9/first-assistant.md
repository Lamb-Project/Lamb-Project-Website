---
title: "Crea tu primer asistente de aprendizaje"
description: "Prepara un tutor para una salida de campo, elige quién gestiona el modelo y pruébalo antes de llevarlo al aula."
translationKey: v09-first-assistant
weight: 10
---

Una alumna recoge agua a las 10. ¿A qué hora debe llegar la muestra al laboratorio? Crea un asistente que la ayude a deducirlo a partir de los apuntes.

**Antes de abrir el formulario**, [prepara la nota y su base de conocimiento](/es/guides/0.9/knowledge/). Al guardar por primera vez se fija el método de recuperación.

## 1. Define la tarea del tutor {#create}

1. Entra en Creator desde tu institución o [desde el curso](/es/guides/0.9/creator-codes/). Comprueba la organización y si trabajas en [un equipo](/es/guides/0.9/teams/).
2. En **Asistentes de Aprendizaje → Crear Asistente**, llámalo `Field_tutor`. Escribe una descripción para el alumnado, por ejemplo «Planifica la salida y comprueba el plazo de entrega de las muestras».
3. Escribe las instrucciones en **Prompt del Sistema**. Prueba con este texto.

> Ayuda al alumnado a planificar la salida. Pregunta a qué hora se tomó la muestra. Usa los apuntes del curso. Si falta una norma, dilo.

4. En **Procesador RAG**, elige **Simple Rag**. Marca `field_course`. Conserva `{context}` y `{user_input}` en la plantilla.

{{< capture src="/es/guides/0.9/img/assistant-field.png" alt="Field_tutor con descripción, instrucciones y el modelo predeterminado seleccionado." caption="Está seleccionado Simple Rag y la casilla field_course está marcada." >}}

## 2. Elige un modelo {#model}

- **Modelo predeterminado** sigue la elección de la organización. Si el administrador la cambia, puede afectar a la siguiente respuesta.
- **Modelo rápido** usa la opción rápida de la organización. Si no está configurada, LAMB usa el modelo predeterminado y conserva tu preferencia.
- Para elegir proveedor y modelo, activa **Modo Avanzado → Modelo específico**. Si la organización desactiva ese modelo, las solicitudes pueden pasar al predeterminado. Lee el aviso al editar. Si guardas el cambio, quedará seleccionado el predeterminado.

## 3. Haz la primera pregunta {#try}

Guarda el asistente. Abre su chat y escribe «Tengo una muestra». Debería preguntarte cuándo la tomaste. Así pruebas el tutor. El panel de **LAMB LEGATUS** te ayuda a crearlo.

[Prueba tres preguntas](/es/guides/0.9/testing/). Al cambiar las instrucciones, inicia una conversación nueva. Cada conversación conserva el mensaje de sistema inicial.
