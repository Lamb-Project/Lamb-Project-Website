---
title: "Conecta LAMB y Moodle"
description: "Configura el enlace del curso y decide por separado si el profesorado puede usar datos de Moodle con LEGATUS."
translationKey: v09-moodle
weight: 190
needs: "Acceso de administración a Moodle y los [datos de registro LTI](/es/guides/0.9/lti/) acordados con quien administra LAMB."
result: "Los dos roles llegan a la pantalla correcta. Sabes qué permisos adicionales hacen falta para las notas o los datos del curso."
---

Si tu campus usa otra plataforma, [pasa a la comprobación de servicios](/es/guides/0.9/operations/).

Para el curso usa la herramienta externa estándar de Moodle. El conector opcional permite a LEGATUS acceder a la cuenta de Moodle del docente. Una actividad LTI funciona sin él. Ninguna de las dos vías requiere instalar un complemento propio en Moodle.

## 1. Registra la herramienta externa {#activity}

En la administración del sitio de Moodle, busca **Herramienta externa → Gestionar herramientas** y configura una herramienta manualmente. Dale un nombre claro, como «Actividad de curso LAMB», y ponla a disposición del curso piloto.

- **LTI 1.3.** Sigue el [registro en ambas plataformas](/es/guides/0.9/lti/#register). En Moodle, usa la URL del conjunto de claves públicas. Copia en LAMB los datos de plataforma de Moodle, incluido el identificador de despliegue.
- **LTI 1.1.** Introduce la URL pública terminada en `/lamb/v1/lti/launch` junto con la [clave global de consumidor y el secreto original](/es/guides/0.9/first-administration/#activity). El valor enmascarado no sirve como secreto.

## 2. Prueba dos veces el mismo enlace {#check}

1. Usa una cuenta docente de prueba. Añade la herramienta LAMB registrada a un curso de pruebas, ábrela y configura un chat.
2. Con otra cuenta matriculada como estudiante, abre el enlace, lee el aviso y entra. Si Moodle incrusta la herramienta, abre el chat en la pestaña que te ofrece. Envía una pregunta, sal y vuelve a abrir la misma actividad de Moodle. Busca tu conversación.

{{< capture src="/en/guides/0.9/img/moodle-entry.png" alt="Moodle muestra el aviso de LAMB en la actividad Classroom." caption="Comprobado con una cuenta de estudiante distinta en Moodle 4.5." >}}

## Comprueba la devolución de notas {#grade-return}

En Evaluación supervisada, activa las calificaciones en la actividad de Moodle y permite que la herramienta las devuelva. LTI 1.3 necesita el servicio de calificaciones y su columna. LTI 1.1 usa Outcomes. Haz una entrega de prueba y revisa el libro de calificaciones cuando el docente publique la nota.

## Opcional · Conecta una cuenta docente de Moodle {#connector}

**Administración.** Autoriza primero los modelos y servicios que pueden recibir contenidos del curso, incluidos nombres. Configura la [clave de cifrado específica y el servicio móvil de Moodle](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/installation/moodle-connector.md). Habilita el conector en la organización con la dirección HTTPS exacta de Moodle. Empieza en modo de solo lectura. Publicar en foros y cambiar notas requiere permisos específicos y aprobación.

Pide a un docente de prueba que [conecte su propia cuenta](/es/guides/0.9/moodle-tasks/#connect) y verifique la lista de cursos. No solicites su token ni el QR de acceso.
