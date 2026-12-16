---
title: "Conecta una herramienta educativa a un asistente"
description: "Limita una clave de la API de Creator a los asistentes previstos, prueba la conexión y comprueba el lanzamiento desde el campus."
translationKey: v09-learning-tool
weight: 140
---

Para un chat de curso, [publica el asistente](/es/guides/0.9/publishing/) y configura la actividad. Sigue esta guía si estás creando una aplicación con interfaz propia, por ejemplo un tutor seguido de un formulario de reflexión.

## 1. Elige a qué accede la aplicación {#key}

Pide que habiliten la API de Creator en la organización. Publica el asistente de prueba y abre la página de claves de API. Crea una clave con una etiqueta reconocible y una caducidad. Selecciona solo el asistente necesario. Dejar la selección vacía puede incluir **todos los asistentes publicados a los que tengas acceso en ese momento**. Comprueba la lista antes de confirmar.

Copia la clave cuando se muestre y guárdala en el almacén de secretos del servidor de la aplicación. Mantenla fuera del navegador y de la configuración del campus. La [clave de acceso a modelos](/es/guides/0.9/llm-access/) de un estudiante tiene otra función.

## 2. Verifica una petición {#verify}

Desde el servidor, usa la clave como token de tipo Bearer. Solicita `GET /v1/models` y comprueba la lista. Usa el `id` exacto del asistente como `model` en `POST /v1/chat/completions`. Envía una pregunta inocua. Si la lista está vacía, revisa la publicación, la selección de la clave y los permisos actuales del docente.

## 3. Prueba la herramienta independiente {#tool}

La [plantilla de aplicación](https://github.com/Lamb-Project/lamb-tool-template/tree/4ad73dc9e278c9a1da2d7f2095c92d96915a2614) tiene sus propios ajustes de LTI 1.1. Registra la URL y credenciales de lanzamiento de la aplicación en un curso de prueba. Comprueba la selección docente, la respuesta del estudiante, el trabajo guardado y la escala de notas al recargar. Verifica la nota en el campus. Retira la clave de prueba al terminar.

[Ejemplo ilustrado anterior con 0.8](/es/guides/0.8/learning-tool/) · [Recursos de desarrollo](/es/developers/)
