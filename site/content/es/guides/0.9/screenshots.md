---
title: "Sobre las capturas"
description: "Comprueba la versión, las fechas y las condiciones de las pruebas."
translationKey: v09-screenshots
weight: 400
---

## ¿Qué versión se muestra? {#build}

Las capturas nuevas se hicieron el 16 de diciembre de 2026 con [LAMB 0.9, revisión `d6c85bdf`](https://github.com/Lamb-Project/lamb/commit/d6c85bdf54a0f55811dae7ba26eebc3315758cd5). Muestran el programa en funcionamiento con personas, cursos y documentos ficticios. Se usa el idioma de la guía cuando hay una captura disponible. Los demás ejemplos muestran los controles en inglés.

## ¿Qué se comprobó? {#examples}

- En el [ejercicio con un archivo](/es/guides/0.9/files/) comprobamos que la norma llegaba al modelo solo en el asistente que tenía el archivo. Un simulador local dio respuestas reproducibles. La prueba verifica qué recibe el asistente y cómo guarda el docente su valoración. Repite las preguntas con el modelo autorizado por tu centro.
- En el [ejercicio con una colección](/es/guides/0.9/knowledge/) usamos el servidor de bases de conocimiento de LAMB y un servicio de prueba local para generar los vectores. La consulta recuperó la frase que ves en la captura. La puntuación de similitud corresponde a este ejemplo.
- El chat del alumnado usó lanzamientos de prueba firmados. En un curso aparte de Moodle 4.5 se comprobó la primera entrada, la apertura en otra pestaña y la vuelta a la misma conversación.
- En el ejercicio con PDF, un simulador local devolvió una puntuación reproducible. Se muestra la revisión docente. Otro modelo puede proponer otra nota.
- Las guías de [códigos de Creator](/es/guides/0.9/creator-codes/#screenshots) y [números aleatorios](/es/guides/0.9/prompt-filters/#screenshots) indican qué ejemplos anteriores conservan. Si los controles difieren, comprueba la revisión y los ajustes de la organización.

[Volver a las guías de 0.9](/es/guides/0.9/)
