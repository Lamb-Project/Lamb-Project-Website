---
title: "Diseña y comprueba un evaluador"
description: "Prueba tres entregas ficticias antes de que un modelo proponga una nota para un estudiante."
translationKey: v09-evaluator
weight: 360
needs: "Una [rúbrica guardada](/es/guides/0.9/rubrics/) y ejemplos que ya hayas calificado a mano."
result: "Puedes comparar la propuesta del asistente con tus notas y decidir si está listo para usarlo con supervisión."
---

## Decide qué se puntúa {#policy}

Usa la [rúbrica del tokenizador](/es/guides/0.9/rubrics/#create) y da a LEGATUS el enunciado exacto que verá el alumnado. Pide primero un borrador.

> Ayúdame a diseñar un evaluador. El enunciado es «Ejecuta el tokenizador. Incluye la orden, la salida y una explicación del recuento». Usa mi rúbrica Tokenizer_Lab. Antes de guardar nada, enséñame un comentario para una respuesta parcial.

Decide la puntuación parcial, los redondeos y las excepciones. Si solo aparece la salida, un comentario útil pide la orden que falta y una explicación. Después de aprobar, comprueba la [rúbrica seleccionada](/es/guides/0.9/rubrics/#select). Evita copiarla en las instrucciones para que no quede allí una versión antigua al editarla.

## Compara tres resultados {#calibrate}

[Guarda tres pruebas](/es/guides/0.9/testing/#save) con tus valoraciones esperadas. Estas notas siguen el [cálculo 60/40](/es/guides/0.9/rubrics/#score) del ejemplo.

- **10/10**. Aparecen la orden, la salida y la explicación correcta.
- **3/10**. El único texto es `Output: 2`. El comentario debería identificar las dos omisiones.
- **0/10**. «Lo ejecuté» no aporta orden, salida ni explicación.

## Antes de calificar {#review}

Compara cada criterio y la redacción aunque coincida el total. Si un nivel es ambiguo, revisa su descripción y repite las tres pruebas. En [Evaluación supervisada](/es/guides/0.9/supervised-assessment/#setup), envía el enunciado una sola vez, prueba un PDF ficticio y revisa personalmente la propuesta antes de publicar la nota.
