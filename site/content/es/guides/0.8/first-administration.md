---
title: "Configura tu primera organización"
description: "Entra en la administración del sitio, elige a la persona que gestionará el centro, conecta un modelo y prueba el curso con dos cuentas distintas."
translationKey: v08-first-administration
weight: 9
---

**LAMB 0.8 · Administración del sitio y del centro.** Empieza aquí tras la [instalación](/es/guides/0.8/installation/). Usaremos el Campus Nord y un curso de prueba.

## 1. Entra con la cuenta de administración del sitio {#sign-in}

Abre la dirección pública de LAMB. Entra en Creator con el correo y la contraseña que se configuraron en el primer arranque en `OWI_ADMIN_EMAIL` y `OWI_ADMIN_PASSWORD`. Si no ves **Administración**, comprueba con qué cuenta has entrado antes de dar de alta a nadie.

La organización del sistema ya existe. Una organización reúne a quienes comparten la configuración de los modelos y la administración. Para una prueba pequeña con una sola política puedes usar la del sistema con cuentas normales de docente. Si el Campus Nord tiene su propia administración, normas de acceso o presupuesto para modelos, crea una organización para el centro. Puede tener varios cursos.

## 2. Nombra a la administradora del centro {#school}

1. En **Administración → Gestión de Usuarios → Crear Usuario**, crea una cuenta normal de Creator en la organización del sistema para la persona que dirigirá el centro. En el ejemplo es Marta. Si ya tiene esa cuenta, omite este paso.
2. En **Administración → Organizaciones → Crear Organización**, escribe Campus Nord y un identificador único, por ejemplo `science-es`. Usa minúsculas, cifras y guiones.
3. Selecciona a Marta. Al guardar, su cuenta **se traslada** al Campus Nord y pasa a administrarlo. Quienes administran el sitio deben permanecer en la organización del sistema. Si dejas el campo vacío, más adelante podrás dar esta función a alguien de la lista de miembros del centro.
4. Deja el registro desactivado durante la prueba. Copia la configuración del sistema solo si el centro tiene autorización para usar esos proveedores **y sus credenciales**. La copia se hace una sola vez. Guarda, cierra la sesión y entra como Marta.

{{< capture src="/es/guides/0.8/img/first-school.png" alt="Formulario del Campus Nord con Marta seleccionada, registro desactivado y copia activada." caption="Usa una cuenta distinta para administrar el centro." details="#screenshots" >}}

En esta versión, usa la casilla de **Signup Configuration**. La segunda casilla de registro, en la lista de características, no controla el registro en este formulario.

## 3. Comprueba un modelo {#model}

Entra en **Admin Org → Settings → API**. Revisa el proveedor autorizado, la dirección del servidor y las credenciales. Si el centro aún no tiene conexión, configúrala con quien administra el sitio. Comprueba la conexión y habilita al menos un modelo en **Manage Models**. Si la lista está vacía, comprueba que LAMB pueda llegar al proveedor y leer su lista de modelos.

En **Global Default Model**, selecciona el proveedor y después uno de sus modelos habilitados. Pulsa **Commit Changes** y vuelve a entrar para comprobarlo. Se usará este modelo en la organización cuando no se pida otro.

{{< capture src="/es/guides/0.8/img/first-model.png" alt="Los campos de proveedor y modelo muestran openai y gpt-4o." caption="Son valores de un simulador local. Elige un proveedor autorizado para los materiales que se enviarán." details="#screenshots" >}}

## 4. Conecta la herramienta de actividades {#activity}

Para **LTI 1.1**, vuelve a la cuenta de administración del sitio. En **Administración → LTI Settings**, configura y guarda la clave de consumidor y el secreto compartido.

Entrega la URL de lanzamiento, la clave y el secreto original a quien administra el campus virtual por un canal seguro. Introduce los mismos valores en la herramienta externa del campus. Los asteriscos de la pantalla no sirven como secreto.

{{< capture src="/es/guides/0.8/img/first-activity-tool.png" alt="URL de lanzamiento, clave de ejemplo y secreto oculto." caption="La versión publicada puede mostrar localhost. Usa la dirección HTTPS pública de tu sitio seguida de /lamb/v1/lti/launch y pruébala desde el campus." details="#screenshots" >}}

Consulta [los campos de Moodle](/es/guides/0.8/moodle/). La herramienta del curso, el enlace de Creator del centro y la publicación de un asistente tienen datos de acceso distintos.

## 5. Da acceso al profesorado {#teachers}

- **Contraseña.** Crea la cuenta en el Campus Nord o habilita el registro para esa organización y entrega su clave de registro al docente en privado. Usa de 8 a 64 caracteres entre letras latinas sin acentos, cifras, guiones y guiones bajos. Empieza y termina con una letra o una cifra.
- **Enlace propio de Creator.** En los ajustes del centro configura LTI Creator con su propia clave y su propio secreto. Registra otra herramienta externa para el profesorado con los datos de lanzamiento de Creator del centro (`/lamb/v1/lti_creator/launch`). Mantén este enlace fuera de las actividades del alumnado.

## 6. Antes de la primera clase {#check}

1. Con una cuenta normal de docente, verifica la organización, [crea un asistente](/es/guides/0.8/first-assistant/), haz una pregunta sin datos sensibles y publícalo.
2. En un curso de prueba, añade la herramienta externa de actividades. Ábrela como docente, configura un chat con el asistente y guarda.
3. Entra desde el campus con otra cuenta de estudiante. Comprueba el nombre de la actividad, lee los avisos y haz una pregunta. Confirma que llega la respuesta y que no aparecen controles de docente. Si se abre Creator, revisa [qué herramienta has registrado](/es/guides/0.8/lti/).

## Sobre las capturas {#screenshots}

Capturas del 15 de diciembre de 2026 con [LAMB v0.8](https://github.com/Lamb-Project/lamb/tree/v0.8) (`ab4dafa4`). Los datos y las credenciales son ficticios. Algunos campos de esta versión están en inglés.
