---
title: "Busca fragmentos en una base de conocimiento"
description: "Sube una nota, recupera una frase y conecta la base de conocimiento a un asistente nuevo."
translationKey: v09-knowledge
weight: 230
needs: "Una nota breve, permiso para indexarla y práctica con [asistentes de un archivo](/es/guides/0.9/files/)."
result: "La consulta devuelve la norma y el archivo de origen. El nuevo tutor puede aplicarla en otra conversación."
---

El [tutor de un archivo](/es/guides/0.9/files/) lee una nota entera. Para textos largos, una **base de conocimiento** es una colección donde LAMB puede buscar. Divide los documentos en fragmentos y envía una selección junto con la pregunta. Es una forma de generación aumentada por recuperación (RAG).

## 1. Prepara una fuente {#note}

Guarda esta frase en un archivo de texto sin formato llamado `field-course.txt`. Deja fuera el precio del equipo de repuesto. Te servirá para [la segunda prueba](/es/guides/0.9/testing/).

> Las muestras de agua deben llegar al laboratorio en un máximo de cuatro horas.

## 2. Crea y carga la base de conocimiento {#ingest}

1. Ve a **Fuentes de Conocimiento → Bases de Conocimiento → Crear Base de Conocimiento**. Llámala `Field course`, añade una descripción y confirma. En este ejemplo se guarda como `field_course`.
2. Ábrela y elige **Incorporar contenido**. Selecciona el archivo y un procesador de texto como `simple_ingest`. Pulsa **Subir archivo** una vez.
3. En **Archivos**, espera a que termine el procesamiento. Si falla, revisa el detalle de la tarea y comprueba que el procesador admite ese formato antes de reintentar.

{{< capture src="/en/guides/0.9/img/knowledge-ingest.png" alt="Archivo field-course.txt con el procesador simple_ingest." caption="Los procesadores disponibles dependen de la instalación." >}}

## 3. Busca la frase {#query}

Abre **Consulta**, escribe «muestras de agua» y pulsa **Enviar consulta**. Comprueba el nombre del archivo y la regla de las cuatro horas. Una puntuación de similitud alta por sí sola no indica si el fragmento responde a tu pregunta.

{{< capture src="/en/guides/0.9/img/knowledge-query.png" alt="La consulta devuelve la regla de las cuatro horas de field-course.txt." caption="Aquí ves el texto recuperado antes de que responda el modelo." >}}

## 4. Úsala en un asistente {#attach}

Crea otro asistente, por ejemplo `Field_library`. Reutiliza [las instrucciones del tutor](/es/guides/0.9/files/#attach). Antes de guardar, elige **Simple Rag** y marca `field_course`. Conserva `{context}` para los fragmentos y `{user_input}` para la pregunta. [Repite las pruebas](/es/guides/0.9/testing/#questions) y compara las respuestas.

{{< capture src="/es/guides/0.9/img/assistant-field.png" alt="Field_tutor con descripción, instrucciones y el modelo predeterminado seleccionado." caption="Está seleccionado Simple Rag y la casilla field_course está marcada." >}}
