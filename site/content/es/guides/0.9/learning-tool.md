---
title: "Conecta una herramienta educativa a un asistente"
description: "Limita una clave de la API de Creator a los asistentes previstos, prueba la conexión y comprueba el lanzamiento desde el campus."
translationKey: v09-learning-tool
weight: 210
needs: "Una aplicación con servidor, la dirección de un LAMB de pruebas y una persona que pueda autorizar el uso de su asistente publicado."
result: "Tu servidor ve solo el asistente acordado y recibe una respuesta usando su identificador exacto."
---

El profesorado prepara asistentes en un espacio de trabajo llamado **Creator**. Tu aplicación llamará a uno de esos asistentes, con sus instrucciones y fuentes. Para gestionar recursos desde un terminal, ve a la [línea de comandos de Creator](/es/guides/0.9/cli/).

## 1. Elige a qué accede la aplicación {#key}

Pide que la organización habilite el acceso a la API. Acuerda un asistente de prueba publicado y confirma su identificador numérico con su propietario. Con una cuenta autorizada de Creator, abre la página de claves de API. Añade una etiqueta y caducidad, selecciona **solo ese asistente** y comprueba la selección. Dejar la lista vacía puede incluir todos los asistentes publicados a los que tenga acceso la cuenta en ese momento.

Copia la clave en el almacén de secretos del servidor de la aplicación cuando aparezca. Mantenla fuera del navegador y de la configuración del curso.

## 2. Verifica una petición {#verify}

Desde tu servidor envía `Authorization: Bearer <key>` a la dirección verificada de LAMB en las dos peticiones. Empieza por `GET /v1/models`. Comprueba que `data` solo contenga el identificador acordado, por ejemplo `lamb_assistant.42`. Si aparece otro asistente, detente y revisa los permisos de la clave. Si la lista está vacía, revisa la publicación y los permisos actuales.

Sustituye el identificador del ejemplo por el que obtuviste. Envía este JSON a `POST /v1/chat/completions` y comprueba la respuesta en `choices[0].message.content`.

```json
{
  "model": "lamb_assistant.42",
  "stream": false,
  "messages": [
    {
      "role": "user",
      "content": "Recogí la muestra a las 10. ¿Hasta qué hora puedo entregarla?"
    }
  ]
}
```

## 3. Opcional · Prueba la integración con un curso {#tool}

La [plantilla de aplicación](https://github.com/Lamb-Project/lamb-tool-template/tree/4ad73dc9e278c9a1da2d7f2095c92d96915a2614) tiene sus propios ajustes de LTI 1.1. Registra la URL y credenciales de lanzamiento de la aplicación en un curso de prueba. Comprueba la selección docente, la respuesta del estudiante, el trabajo guardado y la escala de notas al recargar. Verifica la nota en el campus. Retira la clave de prueba al terminar.

[Ejemplo ilustrado anterior con 0.8](/es/guides/0.8/learning-tool/) · [Recursos de desarrollo](/es/developers/)
