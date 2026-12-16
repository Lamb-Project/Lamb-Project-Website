---
title: "Crea tu primer asistente"
description: "Da una sola tarea al asistente. Comprueba qué hace cuando el estudiante omite un dato importante."
translationKey: v09-first-assistant
weight: 20
needs: "[Entra en Creator](/es/guides/0.9/start-here/) con la organización en la que impartes clase. El archivo del curso puede esperar."
result: "Puedes volver a abrir `Field_coach` y conseguir que pregunte la hora. Sabes qué instrucción cambiar si se inventa el plazo."
---

## Haz que pregunte por el dato que falta {#create}

Un **asistente** es un chat que preparas con una finalidad. Imagina que un estudiante ha recogido agua para el laboratorio. Antes de calcular a qué hora debe entregarla, ¿qué debería preguntarle el asistente?

1. En **Asistentes de Aprendizaje**, pulsa **Crear Asistente**. Escribe `Field_coach` como nombre y «Planifica la recogida de una muestra.» como descripción.
2. El **Prompt del Sistema** contiene las instrucciones que seguirá el asistente. Sustituye el ejemplo por este texto.

> Ayúdame a planificar la entrega de una muestra de agua. Pregúntame a qué hora la recogí. Si no te doy un plazo, pídeme la norma del laboratorio. No la inventes.

## Usa el modelo de tu organización {#model}

El **modelo** genera las respuestas. Deja seleccionado **Modelo predeterminado**. En **Procesador RAG**, elige **No Rag**. Así LAMB deja los archivos del curso fuera de esta primera prueba.

En **Plantilla de Prompt**, sustituye todo el ejemplo por `{user_input}`, incluidas las llaves. Ahí LAMB coloca el mensaje del estudiante. Así evitas que las instrucciones del ejemplo influyan en la conversación.

{{< capture src="/es/guides/0.9/img/teacher-coach.png" alt="Field_coach con No Rag, el modelo predeterminado y una plantilla que solo incluye el mensaje." caption="Revisa los dos cuadros de texto antes de guardar." >}}

{{% details title="Más adelante, si necesitas otro modelo" closed="true" %}}

- **Modelo predeterminado** sigue la elección de la organización. Si el administrador la cambia, puede afectar a la siguiente respuesta.
- **Modelo rápido** usa la opción rápida de la organización. Si no está configurada, LAMB usa el modelo predeterminado y conserva tu preferencia.
- Para elegir proveedor y modelo, activa **Modo Avanzado → Modelo específico**. Si la organización desactiva ese modelo, las solicitudes pueden pasar al predeterminado. Lee el aviso al editar. Si guardas el cambio, quedará seleccionado el predeterminado.

{{% /details %}}

## Pruébalo tú {#try}

Pulsa **Guardar**. Abre el asistente guardado desde **Asistentes de Aprendizaje** y entra en **Chat**. Escribe este mensaje como si fueras un estudiante.

> Tengo una muestra de agua.

¿Te ha preguntado la hora? Prueba a añadir «A las 10». El asistente aún no tiene la norma del laboratorio. Si inventa un plazo, precisa la instrucción, guarda y abre un **chat nuevo** (**Chat History → New**). La conversación anterior conserva sus instrucciones iniciales. Deja este asistente sin publicar.
