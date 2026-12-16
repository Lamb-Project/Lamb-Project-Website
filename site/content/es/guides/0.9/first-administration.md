---
title: "Configura tu primera organización"
description: "Entra en la administración del sitio, asigna el centro a una persona responsable y acuerda con el campus cómo abrir LAMB desde el curso."
translationKey: v09-first-administration
weight: 170
needs: "Una [instalación operativa](/es/guides/0.9/installation/) y las credenciales de administración del primer arranque."
result: "El centro tiene una persona responsable y el equipo del campus sabe qué herramienta de curso registrar."
---

Tu primera tarea como **administrador del sistema** es decidir quién gestionará cada centro. En este ejemplo creamos Campus Nord y lo asignamos a Marta. Si ya tiene responsable, envíale [la guía de la organización](/es/guides/0.9/org-settings/).

## 1. Entra con la cuenta de administración del sitio {#sign-in}

Abre la dirección pública de LAMB. Entra en Creator con el correo y la contraseña que se configuraron en el primer arranque en `LAMB_ADMIN_EMAIL` y `LAMB_ADMIN_PASSWORD`. Si no ves **Administración**, comprueba con qué cuenta has entrado antes de dar de alta a nadie.

La organización del sistema ya existe. Una organización reúne a quienes comparten la configuración de los modelos y la administración. Para una prueba pequeña con una sola política puedes usar la del sistema con cuentas normales de docente. Si el Campus Nord tiene su propia administración, normas de acceso o presupuesto para modelos, crea una organización para el centro. Puede tener varios cursos.

## 2. Nombra a la administradora del centro {#school}

1. En **Administración → Gestión de Usuarios → Crear Usuario**, crea una cuenta normal de Creator en la organización del sistema para la persona que dirigirá el centro. En el ejemplo es Marta. Si ya tiene esa cuenta, omite este paso.
2. En **Administración → Organizaciones → Crear Organización**, escribe Campus Nord y un identificador único, por ejemplo `science-es`. Usa minúsculas, cifras y guiones.
3. Selecciona a Marta. Al guardar, su cuenta **se traslada** al Campus Nord y pasa a administrarlo. Quienes administran el sitio deben permanecer en la organización del sistema. Si dejas el campo vacío, más adelante podrás dar esta función a alguien de la lista de miembros del centro.
4. Deja el registro desactivado durante la prueba. Copia la configuración del sistema solo si el centro tiene autorización para usar esos proveedores **y sus credenciales**. La copia se hace una sola vez. Guarda la organización.

{{< capture src="/es/guides/0.9/img/first-school.png" alt="Formulario del Campus Nord con Marta seleccionada, registro desactivado y copia activada." caption="Usa una cuenta distinta para administrar el centro." details="#screenshots" >}}

## 3. Delega la configuración del modelo {#model}

Facilita a Marta la dirección de Creator, el nombre de la organización y los datos del proveedor autorizado por un canal seguro. Pídele que [elija y compruebe el modelo predeterminado](/es/guides/0.9/org-settings/#models) con su propia cuenta. Anota quién responde del consumo y qué datos se pueden enviar.

## 4. Conecta la herramienta de actividades {#activity}

**LTI** es el estándar que usa el campus para abrir LAMB desde un curso e indicar el rol de la persona. Acordad con la administración del campus qué versión usar. Sigue solo las instrucciones de esa versión.

Para **LTI 1.1**, vuelve a la cuenta de administración del sitio. En **Administración → Configuración LTI**, configura y guarda la clave de consumidor y el secreto compartido.

Entrega la URL de lanzamiento, la clave y el secreto original a quien administra el campus virtual por un canal seguro. Introduce los mismos valores en la herramienta externa del campus. Los asteriscos de la pantalla no sirven como secreto.

{{< capture src="/es/guides/0.9/img/first-activity-tool.png" alt="URL de lanzamiento, clave de ejemplo y secreto oculto." caption="La URL debe usar la dirección HTTPS pública del sitio y acabar en /lamb/v1/lti/launch. La dirección y la clave de la imagen son de una prueba local." details="#screenshots" >}}

Consulta [los campos de Moodle](/es/guides/0.9/moodle/). La herramienta del curso, el enlace de Creator del centro y la publicación de un asistente tienen datos de acceso distintos.

Para **LTI 1.3**, sigue [el procedimiento de registro del campus](/es/releases/0.9/#lti-13). La clave y el secreto anteriores corresponden solo a 1.1.

## 5. Da acceso al profesorado {#teachers}

Acuerda con la persona que gestiona el centro qué vías ofrecer. Ella gestiona las altas en su organización. El equipo del campus registra las herramientas externas.

- **Contraseña.** Crea la cuenta en el Campus Nord o habilita el registro para esa organización y entrega su clave de registro al docente en privado. Usa de 8 a 64 caracteres entre letras latinas sin acentos, cifras, guiones y guiones bajos. Empieza y termina con una letra o una cifra.
- **Desde el curso.** Entrega al docente un [código de creador](/es/guides/0.9/creator-codes/) del Campus Nord. Lo introducirá cuando se lo pida la actividad. Es distinto de la clave de registro.
- **Enlace propio de Creator.** En los ajustes del centro configura LTI Creator con su propia clave y su propio secreto. Registra otra herramienta externa para el profesorado con los datos de lanzamiento de Creator del centro (`/lamb/v1/lti_creator/launch`). Mantén este enlace fuera de las actividades del alumnado.

## 6. Antes de la primera clase {#check}

Confirma que la herramienta externa esté disponible en un curso de prueba y abra LAMB. Organiza una [prueba de acceso con la administración del centro](/es/guides/0.9/organization-check/#verify) usando cuentas distintas de docente y estudiante. Si ven los mismos controles, verifica los roles que envía el campus y la [dirección registrada](/es/guides/0.9/lti/#routes).

## Sobre las capturas {#screenshots}

Capturas del 16 de diciembre de 2026 con la versión preliminar de LAMB 0.9 con chat nativo ([`d6c85bdf`](https://github.com/Lamb-Project/lamb/commit/d6c85bdf54a0f55811dae7ba26eebc3315758cd5)). Las cuentas y las credenciales son ficticias. En versiones anteriores los controles pueden variar.
