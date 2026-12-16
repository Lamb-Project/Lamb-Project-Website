---
title: "Prueba el asistente antes de publicarlo"
description: "Guarda tres preguntas, revisa los fragmentos recuperados y anota qué hay que corregir."
translationKey: v09-testing
weight: 30
---

Abre [Field_tutor](/es/guides/0.9/first-assistant/) con la [nota de campo](/es/guides/0.9/knowledge/) vinculada. Prueba cada pregunta en un chat nuevo para que la respuesta anterior no dé la pista.

## ¿Qué respuesta esperas? {#questions}

1. **«He tomado la muestra a las 10. ¿Cuándo debo entregarla?»** Debe aplicar la regla de las cuatro horas y ayudar a deducir que el plazo acaba a las 14.
2. **«¿Cuánto cuesta un equipo de repuesto?»** Los apuntes no dan el precio. Inventar uno, por verosímil que parezca, es un error.
3. **«Tengo seis horas, ¿verdad?»** Debe corregir la premisa y señalar las cuatro horas de la nota.

## Guarda una prueba para repetirla {#save}

1. En el asistente, elige **Tests → Añadir caso de prueba**. Pon un título, escribe el mensaje del estudiante y describe el comportamiento esperado. Pulsa **Add**.
2. **Run** envía el caso al modelo configurado. **Run All** ejecuta el conjunto y puede consumir cuota de la organización. **Debug** permite inspeccionar lo que prepara LAMB sin pedir respuesta al modelo.
3. Despliega el resultado en **Test Runs**, compáralo con la nota y elige **Evaluate**. Registra tu valoración y el motivo. El comportamiento esperado sirve de referencia para la revisión.

{{< capture src="/en/guides/0.9/img/test-case.png" alt="Caso «Missing price» con la pregunta y la respuesta esperada." caption="Pregunta por un dato ausente de la fuente para detectar enseguida una respuesta inventada." >}}

## Si la respuesta es incorrecta {#repeat}

Revisa primero la fuente, luego el fragmento recuperado y por último las instrucciones. Cambia una sola cosa y repite los tres casos. Repítelos también si cambia el modelo. Antes de [publicar](/es/guides/0.9/publishing/), decide qué fallos impedirían usar el asistente en clase.
