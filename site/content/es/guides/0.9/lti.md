---
title: "Elige el enlace correcto para el campus virtual"
description: "Registra una actividad de curso, un acceso docente a Creator o un asistente publicado mediante LTI 1.1 o 1.3."
translationKey: v09-lti
weight: 180
needs: "La dirección pública HTTPS, una [organización configurada](/es/guides/0.9/first-administration/) y alguien que pueda registrar herramientas en el campus."
result: "Puedes identificar el destino, el protocolo y la organización elegidos y ver la pantalla prevista desde un curso de prueba."
---

El estándar **Learning Tools Interoperability (LTI)** permite a una plataforma como Moodle abrir LAMB indicando el rol de la persona en el curso. Para un curso nuevo usa la **actividad de curso**. El docente ve la configuración o el panel. El estudiante ve la actividad asignada.

## ¿Qué página debe abrirse? {#routes}

| Destino | Ruta de lanzamiento LTI 1.1 | Parámetros personalizados LTI 1.3 |
|---|---|---|
| Actividad de curso | `/lamb/v1/lti/launch` | Omite `lamb_tool` |
| Creator | `/lamb/v1/lti_creator/launch` | `lamb_tool=creator` + `organization=<slug>` |
| Un asistente publicado | `/lamb/v1/lti_users/lti` | `lamb_tool=assistant` + `assistant=<clave-de-publicación>` |

En **1.1**, usa la pareja de clave y secreto correspondiente a la fila. Proceden, respectivamente, de los ajustes globales de actividad, la configuración de Creator de la organización y la publicación individual. Restringe el enlace de Creator al profesorado. Una publicación directa puede abrirse sin el aviso del chat de curso nuevo. Explica al alumnado quién tiene acceso antes de usar esa vía.

En **1.3**, los tres usan las direcciones comunes de inicio y lanzamiento indicadas abajo. Introduce cada parámetro por separado en el campus. Sustituye el identificador corto de la organización o la clave de publicación. No escribas secretos ni credenciales de cuentas en estos campos.

## Registra LTI 1.3 manualmente {#register}

1. En los ajustes LTI del administrador del sistema, copia las direcciones HTTPS públicas de inicio (`/lamb/v1/lti/login`), lanzamiento y redirección (`/lamb/v1/lti/launch`) y claves públicas (`/lamb/v1/lti/jwks`).
2. Crea la herramienta externa en el campus e introduce esas direcciones. Para devolver notas, habilita el servicio de calificaciones y proporciona una columna para la actividad.
3. Registra en LAMB el emisor, los identificadores de cliente y despliegue y las direcciones de autorización, token y claves de la plataforma. Elige las organizaciones y destinos de notas permitidos. Prueba con dos cuentas en [Moodle](/es/guides/0.9/moodle/) o en tu campus.

[Pantallas de registro](/es/releases/0.9/#lti-13) · [Referencia técnica](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/architecture/lti_landscape.md)
