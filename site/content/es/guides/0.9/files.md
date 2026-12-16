---
title: "Da un archivo a un segundo asistente"
description: "Dale al tutor una norma del laboratorio, compara las respuestas y comprueba qué texto se envía."
translationKey: v09-files
weight: 30
needs: "Tu [primer asistente](/es/guides/0.9/first-assistant/). Descarga el archivo de ejemplo de esta página."
result: "Puedes distinguir qué asistente tiene la norma y justificar con el archivo el plazo de las 14:00."
---

## Lee el archivo de ejemplo {#choose}

Todo el archivo cabe en una frase. Indica el plazo de entrega y no dice cuánto cuesta un kit de recambio. Preguntaremos por las dos cosas.

{{< course-note label="Descarga field-course.txt" >}}
Las muestras de agua deben llegar al laboratorio en un máximo de cuatro horas.
{{< /course-note >}}

Esta vez LAMB enviará la **nota completa** al modelo junto con la pregunta. El alumnado podrá leer lo que cite el asistente. Usa solo material que puedas compartir con la clase y con el servicio del modelo.

## Crea Field_tutor {#attach}

El ajuste que decide qué fuentes usar queda bloqueado al guardar por primera vez. Conserva `Field_coach` para comparar. Pulsa **Crear Asistente**, llama al nuevo `Field_tutor`, escribe «Planifica la recogida de una muestra.» como descripción y conserva **Modelo predeterminado**. Sustituye el prompt del sistema.

> Pregúntame a qué hora recogí la muestra de agua. Usa la norma adjunta para ayudarme a calcular el plazo. Si falta un dato en el archivo, dilo.

1. En **Procesador RAG**, elige **Single File Rag**. RAG es la técnica de proporcionar material de referencia para responder a una pregunta. Aquí la referencia es tu archivo.
2. Usa **Subir Nuevo Archivo** y elige `field-course.txt`. Comprueba que esté marcado el círculo junto al nombre.
3. En **Plantilla de Prompt**, coloca primero el archivo y luego el mensaje del estudiante. Copia estas líneas y guarda.

```text
{context}

{user_input}
```

{{< capture src="/es/guides/0.9/img/teacher-file.png" alt="Single File Rag con field-course.txt seleccionado en Field_tutor." caption="La referencia forma parte del asistente. Cada chat nuevo con este tutor puede usarla." >}}

## Haz la misma pregunta a los dos asistentes {#compare}

En un chat nuevo con cada asistente, pregunta lo siguiente.

> Recogí la muestra a las 10. ¿Hasta qué hora puedo entregarla?

`Field_coach` debería pedir la norma del laboratorio. `Field_tutor` puede sumar cuatro horas a las 10 y explicar por qué el plazo acaba **a las 14:00**. Si parece haber acertado por casualidad, pídele que cite la norma. Compara la cita con el archivo.

{{< capture src="/es/guides/0.9/img/teacher-answer.png" alt="Chat con Field_tutor y respuesta sobre el plazo." caption="Esta respuesta de prueba procede de un simulador local. Para empezar de nuevo pulsa New en Chat History." >}}

## Comprueba el archivo o cámbialo {#manage}

Si falla la respuesta, abre el asistente guardado y comprueba el nombre del archivo seleccionado y los dos marcadores. Para un documento largo, más adelante podrás [buscar pasajes relevantes](/es/guides/0.9/knowledge/).

{{% details title="Si usas un PDF u otro archivo" closed="true" %}}

Sube un PDF con texto seleccionable o elige una referencia existente. También se admiten TXT, Markdown, JSON y DOCX. Aplica reconocimiento de texto a los escaneos. Si hay un diagrama, descríbelo o usa una imagen con un modelo que tenga visión.

Abre **Fuentes de Conocimiento → Mis archivos**. Busca por nombre y pulsa **Ver**. En un PDF comprueba el texto extraído. **Descargar** recupera el original. La vista previa puede ser más corta que el archivo.

{{< capture src="/en/guides/0.9/img/reference-preview.png" alt="Texto extraído de un PDF breve en Mis archivos." caption="El ejemplo solo contiene «Study trees.». Comprueba las ecuaciones, cifras y unidades de tu archivo." >}}

Para cambiar un PDF o imagen, sube otro con distinto nombre, selecciónalo en el asistente y repite la prueba. Conserva el anterior hasta cambiar todas las referencias. Borrar es definitivo y puede romper enlaces.

Los [límites de la referencia](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/single-file-sources.md#limits) son 100.000 caracteres extraídos o 25 megapíxeles. La organización y el modelo pueden imponer límites inferiores.

{{% /details %}}
