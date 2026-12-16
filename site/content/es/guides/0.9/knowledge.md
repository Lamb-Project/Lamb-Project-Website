---
title: "Añade y comprueba los materiales del curso"
description: "Sube una nota, recupera una frase y conecta la base de conocimiento a un asistente nuevo."
translationKey: v09-knowledge
weight: 20
---

Con la generación aumentada por recuperación (RAG), LAMB busca fragmentos en tus fuentes y los incluye en la petición al modelo. Empieza por una frase que puedas comprobar. Usa solo material autorizado para los servicios de indexación y los modelos de tu institución.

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

[Crea el tutor](/es/guides/0.9/first-assistant/). Antes de guardar, elige **Simple Rag** y marca `field_course`. Comprueba que la plantilla incluye `{context}` para los fragmentos y `{user_input}` para la pregunta. Si ya guardaste el asistente con **No Rag**, crea otro. El procesador queda bloqueado al editar.
