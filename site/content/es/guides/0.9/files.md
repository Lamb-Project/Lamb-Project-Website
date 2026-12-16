---
title: "Usa un archivo de referencia en un asistente"
description: "Elige entre una referencia y una colección con búsqueda. Revisa, sustituye y elimina tus archivos."
translationKey: v09-files
weight: 80
---

## Decide cuánto debe leer el modelo {#choose}

Para un protocolo breve de laboratorio que afecta a todas las respuestas, envía una referencia con cada pregunta. Para un manual con muchos temas, [busca fragmentos concretos](/es/guides/0.9/knowledge/#query). Si se trata de un [adjunto del estudiante](/es/guides/0.9/student-chat/#files), abre la conversación. Cada archivo tiene un público distinto.

## Comprueba el PDF antes de guardar {#attach}

1. Crea un asistente. En **Modo avanzado**, elige **Single file RAG** (`single_file_rag`) en las opciones de recuperación. Conserva `{context}` para la referencia y `{user_input}` para la pregunta en la [plantilla](/es/guides/0.9/templates/#placeholders).
2. Sube un PDF con texto seleccionable o elige una referencia existente. También se admiten TXT, Markdown, JSON y DOCX. Aplica reconocimiento de texto a los escaneos. Si hay un diagrama, descríbelo o usa una imagen con un modelo que tenga visión.
3. Guarda y pregunta por el plazo exacto. Contrasta la respuesta con el PDF. Quien use el asistente puede ver lo que cite. Usa solo fuentes que puedas compartir con ese público y ese modelo.

## Revisa o sustituye un archivo {#manage}

Abre **Fuentes de Conocimiento → Mis archivos**. Busca por nombre y pulsa **Ver**. En un PDF comprueba el texto extraído. **Descargar** recupera el original. La vista previa puede ser más corta que el archivo.

{{< capture src="/en/guides/0.9/img/reference-preview.png" alt="Texto extraído de un PDF breve en Mis archivos." caption="El ejemplo solo contiene «Study trees.». Comprueba las ecuaciones, cifras y unidades de tu archivo." >}}

Para cambiar un PDF o imagen, sube otro con distinto nombre, selecciónalo en el asistente y repite la prueba. Conserva el anterior hasta cambiar todas las referencias. Borrar es definitivo y puede romper enlaces.

Los [límites de la referencia](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/single-file-sources.md#limits) son 100.000 caracteres extraídos o 25 megapíxeles. La organización y el modelo pueden imponer límites inferiores.
