---
title: "Crea un código de Creator para el profesorado"
description: "Gestiona el acceso docente desde el curso, limita los usos y redacta el mensaje de ayuda."
translationKey: v09-creator-codes
weight: 140
needs: "La [configuración de tu organización](/es/guides/0.9/org-settings/) y la confirmación de que el profesorado puede abrir una actividad de LAMB en el campus."
result: "Tienes un código activo guardado en privado, puedes consultar sus usos y sabes qué leerá un docente sin código."
---

Un **código de Creator** permite al profesorado incorporarse a tu organización al entrar por primera vez desde un curso. Cada persona recibe una cuenta propia. Un código activo puede servir a varios docentes.

**¿Eres docente?** Ve directamente a [dónde introducir el código](/es/guides/0.9/start-here/#enter-the-code).

## Antes de empezar {#before-you-start}

- Confirma con el equipo del campus que LAMB esté disponible como actividad en el curso de prueba. La plataforma del campus (LMS) identifica al docente al abrir la actividad.
- Los códigos son de una **organización**. La organización del sistema también puede tener códigos, lo que sirve a una instalación que no tiene ninguna otra. Una cuenta creada con uno de sus códigos es un usuario normal, no un administrador.
- Los administradores necesitan el rol de administrador en esa organización. Los docentes necesitan el rol de profesor en el curso del LMS.

Un código solo sirve a una persona que el LMS presenta como docente, y solo en la página que LAMB devuelve cuando esa persona abre una actividad. Un estudiante no puede usarlo, y nadie puede usarlo desde fuera del LMS. Dentro de esos límites, cualquier docente que tenga el código puede entrar en tu organización mientras el código esté activo: usa la fecha de caducidad, el límite de usos y el botón **Desactivar** para mantener el control.

## Crea un código {#create-a-code}

1. Inicia sesión en LAMB Creator y abre **Admin Org → Settings → LTI Creator**. Baja hasta **Códigos de creador**.
2. En **Nuevo código**, escribe una **Etiqueta**, por ejemplo el cuatrimestre o la facultad. La etiqueta es para ti: los docentes no la ven. Añade una **Fecha de caducidad**, un **Límite de usos**, las dos cosas o ninguna.

   {{< capture src="/en/guides/0.9/img/codes-form.png" alt="Formulario de código de Creator con etiqueta Field course y límite de 30 usos." caption="Cada docente obtiene su propia cuenta. Volver a entrar no consume otro uso." >}}

3. Pulsa **Crear código**. LAMB muestra el código una sola vez: tres grupos de cuatro caracteres. Pulsa **Copiar**, pásalo a tus docentes y después pulsa **Ya lo he guardado**.
4. A partir de ese momento, la lista muestra los cuatro últimos caracteres del código, su estado, cuántos docentes lo han usado y cuándo caduca. LAMB no conserva el código, así que no puede volver a mostrarlo. Si se pierde un código, crea otro.

   {{< capture src="/images/guides/0.9/creator-codes-admin-list.png" alt="La lista de códigos de creador: Summer school 2027, desactivado, 0 de 10 usos; Autumn term 2026, activo, 1 de 30 usos; un aviso dice que el primero se ha desactivado; debajo, el texto de la organización" caption="Un docente ha usado el código de otoño. El de verano está desactivado hasta que haga falta. Datos de demostración." details="#screenshots" >}}

**Desactivar** detiene un código al instante y **Activar** lo recupera. Desactivar un código no afecta a las cuentas que ya se crearon con él. Un código cuya fecha ha pasado aparece como **Caducado**; uno que ha llegado a su límite, como **Agotado**.

## Escribe el mensaje que verá el profesorado {#write-the-text}

Un docente que llega sin cuenta, y quizá sin código, necesita saber a quién pedirlo. En la misma pantalla, **Texto para docentes sin cuenta** contiene ese mensaje: escríbelo en **Texto de esta organización** y pulsa **Guardar texto**. **Restaurar el texto predeterminado** vuelve al texto por defecto. Incluye un contacto. Cualquiera que llegue a esa pantalla podrá leerlo. No incluyas el código en el mensaje.

Dónde aparece el texto depende de cómo esté conectado el LMS:

- **Con LTI 1.1**, LAMB no conoce la organización del docente hasta que se introduce el código, así que la página muestra el **texto predeterminado de la instalación**. Lo escribe el administrador del sistema en esta misma pantalla, en la organización del sistema. El texto de tu organización aparece bajo el mensaje cuando se rechaza uno de tus códigos por estar desactivado, caducado o agotado.
- **Con LTI 1.3**, cuando el registro del LMS está habilitado para una sola organización, la página muestra desde el principio el texto de esa organización.

## Qué enviar al profesorado {#enter-the-code}

Envía por privado el código, el nombre del curso, el título de la actividad, la fecha de caducidad y [las instrucciones para entrar como docente](/es/guides/0.9/start-here/#enter-the-code). Quien ya tenga cuenta puede llegar directamente a la configuración. Para comprobar el acceso, pregunta qué organización aparece bajo su nombre en Creator.

## Si el código se rechaza {#if-refused}

Pregunta qué mensaje aparece. La última columna indica qué puedes responder. Evita pedir capturas que muestren el código.

{{< capture src="/images/guides/0.9/creator-codes-teacher-refused.png" alt="La misma página con un mensaje en rojo: That code is not valid. Check it and try again. El campo Creator code está vacío y listo para otro intento" caption="Un código que no existe. Datos de demostración." details="#screenshots" >}}

| Mensaje | Qué significa | Qué hacer |
|---|---|---|
| That code is not valid. Check it and try again. | No existe ningún código así en este LAMB. | Revisa los caracteres. Los códigos nunca contienen 0, O, 1 ni I. |
| This code is no longer active. | Un administrador lo ha desactivado. | Pide un código vigente. El texto de la organización, bajo el mensaje, dice a quién. |
| This code has expired. | Su fecha ha pasado. | Pide un código vigente. |
| This code has reached its limit of uses. | Lo han usado tantos docentes como permitía. | Pide un código vigente. |
| Too many attempts. Wait a few minutes, then open the activity from your LMS again. | Cinco intentos rechazados en quince minutos. | Espera quince minutos y vuelve a abrir la actividad. |
| You already have an account in this organization. Go back and choose it. | El código es de una organización a la que ya perteneces. | Vuelve atrás y elige esa organización. |
| An account for this LMS user already exists in this organization, obtained from another LMS. Ask your LAMB administrator. | Alguien con el mismo número de usuario en otro LMS tiene esa cuenta. | Pregunta a tu administrador. |
| This code belongs to an organization that your LMS is not connected to. | Con LTI 1.3, el código tiene que ser de una organización habilitada para tu LMS. | Pregunta a tu administrador. |
| Your LAMB account in this organization is disabled. | Un administrador ha desactivado tu cuenta. | Pregunta a tu administrador. |
| Session expired. | La página ha estado abierta más de quince minutos. | Vuelve a abrir la actividad desde el LMS. |

## Más de una organización {#several-organizations}

Cada organización gestiona sus códigos. Si alguien trabaja en otro centro, envíale [las instrucciones para añadir una segunda organización](/es/guides/0.9/start-here/#several-organizations). Comprueba la organización seleccionada antes de guardar la actividad. La elección queda fijada para esa actividad.

## Si el docente pierde el enlace de vuelta {#activity-and-creator}

La barra de vuelta dura hasta cuatro horas desde que se abre la actividad. La página de configuración caduca a las dos horas. El docente que ya tiene cuenta puede [volver a abrir la actividad](/es/guides/0.9/start-here/#returning) sin usar otro código. Si le aparece otra actividad, pregúntale qué pestaña ha usado.

## Comprueba una cuenta existente {#identity}

LAMB usa la identidad del campus para acceder desde el curso. Un cambio de correo no crea una cuenta nueva. Quien ya usó el enlace de Creator para docentes puede tener cuenta vinculada al campus y saltarse la pantalla del código.

## Lo que un código no hace {#limits}

- No convierte a nadie en administrador. Un administrador del sistema puede promover una cuenta después.
- No da una contraseña. Una cuenta que entra en LAMB con un correo y una contraseña es una cuenta aparte: se usa en la página de inicio de sesión de LAMB y no interviene en las actividades que se abren desde el LMS, aunque su correo sea el que envía el LMS.
- No es la clave de registro de la organización, que pertenece al formulario de registro de la página de inicio de sesión de LAMB. Cada una se rechaza en el lugar de la otra.
- El enlace específico de Creator abre el espacio docente. Las invitaciones de equipo y los códigos de clase dan acceso a un equipo.

## Sobre las capturas {#screenshots}

El formulario Field course se capturó el 16 de diciembre en `d6c85bdf`. Dos docentes de prueba usaron el mismo código y obtuvieron cuentas distintas. Las otras imágenes muestran la versión preliminar del 15 de noviembre. Algunas etiquetas han cambiado. Los datos son ficticios.
