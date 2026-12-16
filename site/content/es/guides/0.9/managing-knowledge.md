---
title: "Prepara los PDF y mejora la recuperación"
description: "Elige cómo dividir una fuente, comprueba una ilustración y corrige un fragmento que ha perdido su contexto."
translationKey: v09-managing-knowledge
weight: 240
needs: "Una [base de conocimiento](/es/guides/0.9/knowledge/) que puedas editar y el original para comparar."
result: "Puedes rastrear la respuesta hasta un fragmento que conserve las condiciones o excepciones del original."
---

## Elige un procesador {#sources}

En [Ingestar contenido](/es/guides/0.9/knowledge/#ingest), usa `simple_ingest` para texto plano. Si falla la importación de un vídeo, consigue una transcripción autorizada, comprueba los nombres de quienes hablan y sube el texto.

Para un PDF, prueba `markitdown_plus_ingest` si está disponible. En esta versión preliminar elige `standard` y ajusta la longitud y el solapamiento. Comprueba preguntas del principio, la mitad y el final del documento.

**Límites conocidos.** El [modo por páginas](https://github.com/Lamb-Project/lamb/issues/654) puede desplazar las referencias una página. El [modo por secciones](https://github.com/Lamb-Project/lamb/issues/655) puede omitir texto y figuras. Si ya importaste el PDF, contrasta una muestra antes de usar sus citas.

## Comprueba las figuras y las tablas {#images}

1. Elige `basic` en `image_descriptions` para extraer imágenes en local con el nombre de archivo como etiqueta. En esta versión, `llm` envía las imágenes a OpenAI. Comprueba antes que tengas permiso.
2. [Busca un pie de figura](/es/guides/0.9/knowledge/#query). Comprueba con una cuenta de estudiante que el enlace abre la imagen. Contrasta un valor de una tabla con su encabezado y unidad en el PDF. Si se han separado, sube un extracto de texto corregido.

## Corrige una fuente {#update}

En **Archivos**, el propietario puede usar **Editar cita** para atribuir la fuente en todos sus fragmentos. Si aparece **Regenerar fragmentos** y la regla de las cuatro horas ha perdido el sujeto, aumenta el tamaño o el solapamiento. Mantén el solapamiento por debajo del tamaño. Regenera, repite la consulta y comprueba que la regla y «muestras de agua» aparecen juntas.
