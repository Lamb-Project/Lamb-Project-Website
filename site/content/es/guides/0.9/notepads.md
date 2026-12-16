---
title: "Asigna un ejercicio del bloc de notas a cada chat"
description: "Elige un caso completo por título, posición o sorteo y comprueba qué página ha usado el asistente."
translationKey: v09-notepads
weight: 290
needs: "Varios casos prácticos y un asistente en el que puedas [insertar un filtro](/es/guides/0.9/prompt-filters/)."
result: "Puedes identificar la página elegida y confirmar que el asistente usa el caso entero."
---

Una [base de conocimiento](/es/guides/0.9/knowledge/) busca fragmentos relacionados con una pregunta. El bloc de notas incorpora una página completa al mensaje de sistema al inicio de la conversación. Úsalo para mantener el mismo caso durante todo el ejercicio.

## Escribe dos páginas {#write}

En **Fuentes de Conocimiento → Blocs de notas**, elige **Nuevo bloc de notas**. Llámalo `Equilibrium`. Pon un título distinto y un ejercicio breve en cada página. Usa **Añadir página** y luego **Guardar bloc de notas**.

{{< capture src="/es/guides/0.9/img/notepad-editor.png" alt="Ejercicio de equilibrio con las páginas Balance y Heat." caption="Usa material de práctica que puedas divulgar. El modelo recibe la página y puede repetirla." >}}

## Elige una página en el asistente {#draw}

1. Edita el asistente. En **Modo Avanzado**, abre [los filtros](/es/guides/0.9/prompt-filters/) y elige **Añadir página del bloc de notas**. Selecciona el bloc y asígnale un nombre corto como `lab`.
2. Selecciona por título para mantener `Heat` aunque cambie el orden, por número para una posición fija o por sorteo para un intervalo. Inserta el marcador en las instrucciones de sistema.
3. Pulsa **Ver ejemplo** y revisa el texto. Guarda e inicia una conversación nueva. El panel de la actividad muestra el nombre corto, número, título y revisión de la página.

{{< capture src="/es/guides/0.9/img/notepad-draw.png" alt="El sorteo incluye desde la página uno, Balance, hasta la dos, Heat." caption="La vista previa no fija el siguiente sorteo de un estudiante." >}}

## Si cambia el bloc {#changes}

Un chat nuevo permite otro sorteo y puede repetir página. Úsalo para practicar. Para mantener una asignación fija por estudiante necesitas otro método. Las conversaciones nuevas usan la última revisión guardada. Comprueba los enlaces si cambias títulos, reordenas páginas o dejas de compartir el bloc. Las conversaciones abiertas conservan su texto inicial. [Edición y permisos](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/notepads.md#editing-and-sharing).
