---
title: "Convierte una grabación en apuntes"
description: "Elige el servicio de transcripción, corrige el texto y guarda una copia antes de salir de Creator."
translationKey: v09-transcription
weight: 260
needs: "Un audio autorizado y un servicio de transcripción habilitado en tu organización."
result: "Puedes volver a abrir la transcripción exportada y localizar tus correcciones."
---

## Comprueba el destino {#service}

En tu sesión personal de Creator, abre **Fuentes de Conocimiento → Transcribir audio**. Si falta el enlace, pregunta a la administración si la organización ha activado un servicio de transcripción. Selecciona el servicio y comprueba el destino, los formatos y el tamaño máximo.

Usa una grabación breve que puedas compartir con ese proveedor. Un debate de clase puede incluir voces o nombres de otras personas. El proveedor puede cobrar por el proceso o conservar una copia.

## Transcribe una muestra breve {#send}

1. Elige el archivo. Un servicio whisper.cpp admite WAV PCM. Para otros servicios, consulta los [formatos](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/creator-transcription.md#limits). Convierte o divide la grabación antes si hace falta.
2. Elige el idioma del audio o la detección automática. Pulsa **Enviar y transcribir**. **Dejar de esperar** interrumpe la petición del navegador. Antes de repetirla comprueba si el proveedor sigue procesando el archivo.

## Guarda y utiliza el texto corregido {#export}

Vuelve a escuchar las cifras, fechas y términos técnicos. Corrige «catorce horas» por «cuatro horas» solo si lo confirma el audio. Pulsa **Descargar texto** y abre el archivo guardado. Al salir de la página se vacía el editor.

{{< capture src="/en/guides/0.9/img/transcription.png" alt="Transcripción editable con el botón de descarga del texto." caption="El ejemplo utiliza un servicio local de prueba. Comprueba el texto descargado antes de añadirlo a una base de conocimiento." >}}
