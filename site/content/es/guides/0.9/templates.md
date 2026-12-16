---
title: "Reutiliza plantillas e instrucciones"
description: "Da a varios tutores el mismo enfoque didáctico y comprueba qué recibe cada uno."
translationKey: v09-templates
weight: 270
needs: "Una instrucción que quieras reutilizar y un [asistente que puedas editar](/es/guides/0.9/first-assistant/)."
result: "Puedes cargar la plantilla en otro borrador y localizar dónde se insertarán la pregunta y las fuentes."
---

## Redacta los dos campos {#placeholders}

Abre **Plantillas de Prompt → Nueva Plantilla** y llámala «Tutor de campo». El **mensaje de sistema** define la tarea del tutor. Prueba esta instrucción.

> Pide al estudiante que explique su cálculo. Si falta un dato en el material, indica cuál.

Para un tutor documental, pon estas dos líneas en la **plantilla del mensaje**. Conserva las llaves. Aquí LAMB inserta los fragmentos recuperados y la pregunta. Para una rúbrica, conserva el formato que sugiere el procesador.

```text
Material del curso {context}
Pregunta del estudiante {user_input}
```

## Añade un párrafo {#instruction}

Abre **Añadir una instrucción**, revisa **Parafrasear las fuentes** y pulsa **Añadir al mensaje de sistema**. Edita el nuevo párrafo y guarda. Conserva el idioma en que lo añadiste.

{{< capture src="/en/guides/0.9/img/writing-instruction.png" alt="Vista previa de la instrucción para parafrasear bajo el mensaje de sistema." caption="Puedes leer la vista previa sin modificar el borrador." >}}

## Aplica y prueba {#reuse}

En el [editor del asistente](/es/guides/0.9/first-assistant/#create), guarda primero el texto del borrador. **Cargar Plantilla** copia los dos campos en el formulario. Selecciona aparte la base de conocimiento. Guarda y [prueba una pregunta sin respuesta en el material](/es/guides/0.9/testing/#questions). Repite la comprobación en cada asistente que use el texto.
