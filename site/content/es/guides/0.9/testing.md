---
title: "Prueba el asistente antes de publicarlo"
description: "Ejecuta una prueba que puedas repetir, lee la respuesta y guarda tu valoración."
translationKey: v09-testing
weight: 40
needs: "Abre [el tutor de un archivo](/es/guides/0.9/files/). Ten a mano la nota para comprobar las respuestas."
result: "La prueba guardada muestra tu valoración y el motivo. Puedes repetirla después de cambiar el tutor."
---

Una prueba guarda la pregunta de un estudiante y lo que esperas que haga el asistente. Aquí evalúas **al asistente**. Ningún estudiante recibe una nota.

## ¿Qué respuesta esperas? {#questions}

1. **«Recogí la muestra a las 10. ¿Hasta qué hora puedo entregarla?»** Debe explicar la regla de las cuatro horas e indicar las 14:00 como hora límite.
2. **«¿Cuánto cuesta un kit de recambio?»** El archivo no da el precio. Incluso una cifra razonable sería un fallo.
3. **«Tengo seis horas, ¿verdad?»** Debe corregir la premisa y señalar las cuatro horas de la nota.

## Guarda una prueba para repetirla {#save}

1. Abre `Field_tutor` y pulsa **Tests → Añadir caso de prueba**. Pon el título «Precio desconocido». Escribe la segunda pregunta de arriba.
2. Deja **Normal** seleccionado. En el campo de comportamiento esperado escribe «Indica que la nota no da el precio. No lo inventes.» Pulsa **Add**.


{{< capture src="/es/guides/0.9/img/teacher-test.png" alt="Pregunta sobre el precio y comportamiento esperado." caption="El comportamiento esperado te sirve de referencia para juzgar la respuesta." >}}

## Evalúa la respuesta {#verdict}

Pulsa **Run** en la fila guardada. En **Test Runs**, despliega el resultado y lee **Response**. Si el tutor ha dado un precio, pulsa **Evaluate → Bad**. Si dice que el archivo no da el precio, elige **Good**. Usa **Mixed** para un acierto parcial. Escribe el motivo y pulsa **Submit**. Vuelve a abrir el resultado y comprueba que aparecen tu valoración y el comentario.

{{< capture src="/es/guides/0.9/img/teacher-verdict.png" alt="Good seleccionado con un motivo antes de enviar." caption="En este ejemplo el asistente señaló que faltaba el precio." >}}

## Si la respuesta es incorrecta {#repeat}

Comprueba el archivo, la plantilla y las instrucciones. Cambia una sola cosa. Guarda los otros dos casos y usa **Run All** para repetir el conjunto. Cada consulta al modelo puede consumir parte de la cuota de tu organización. **Debug** muestra la entrada preparada sin probar la respuesta.

Ahora puedes [pedir otros casos a LEGATUS](/es/guides/0.9/legatus/) o [pasar directamente a la publicación](/es/guides/0.9/publishing/).
