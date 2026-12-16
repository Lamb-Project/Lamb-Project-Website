---
title: "Elige modelos, permisos y límites"
description: "Comprueba qué servicio recibe cada tarea y qué controla la organización."
translationKey: v09-org-settings
weight: 260
---

## Identifica el modelo de cada petición {#models}

Abre la organización correcta en **Org Admin → Settings → API**. Primero [comprueba una conexión](/es/guides/0.9/first-administration/#model). Anota qué materiales están autorizados para cada destino.

- **Asistente o evaluador.** Define un modelo predeterminado y, si conviene, uno rápido. Si falta el rápido o se deshabilita el modelo específico, la siguiente petición puede ir al predeterminado. Comprueba que pueda recibir los mismos documentos, incluidos los PDF de evaluación.
- **LAMB LEGATUS.** Revisa su proveedor y modelo y luego el modelo de traducción opcional. Pulsa **Guardar configuración de LAMB LEGATUS**. Comprueba también qué servicio explica las aprobaciones. El contenido del curso puede conservar nombres e identificadores.
- **Multimedia y fuentes.** Revisa por separado la [extracción de imágenes](/es/guides/0.9/managing-knowledge/#images), la transcripción y la indexación. Aunque el chat sea local, estos servicios pueden ejecutarse en otro lugar.

## Habilita las funciones necesarias {#tools}

En **Settings → General**, revisa los equipos y los complementos de importación permitidos en bibliotecas. Prueba con una cuenta docente ordinaria. En [Moodle](/es/guides/0.9/moodle/#connector), empieza por la lectura. Revisa aparte los permisos de publicación y calificación. Para el [acceso a modelos](/es/guides/0.9/llm-access/#teacher), fija una cuota de prueba y verifica los modelos permitidos.

## Comprueba un límite de publicación {#limits}

En **Cuotas de publicación**, compara el límite de la organización con el número de asistentes publicados por el docente y cualquier excepción individual. Antes de cambiarlo, comprueba cuáles se usan en cursos. Retirar un recurso activo puede interrumpir una clase. La cuota cuenta asistentes. El [consumo de tokens](/es/guides/0.9/operations/#usage) tiene controles propios.
