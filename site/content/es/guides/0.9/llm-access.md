---
title: "Da acceso a modelos desde las herramientas del alumnado"
description: "Define el presupuesto de la clase, entrega claves individuales y distingue entre bloquear el acceso y revocar una clave."
translationKey: v09-llm-access
weight: 290
---

Para una práctica de programación con el editor de cada estudiante, elige la actividad de acceso a modelos. Cada participante obtiene una clave personal de la pasarela de la institución. Requiere la pasarela opcional y una asignación para el docente. Puedes configurarla sin publicar un asistente.

## Docente · Limita la primera sesión {#teacher}

1. Pregunta qué modelos, herramientas y datos están permitidos. Añade la [herramienta del curso](/es/guides/0.9/lti/) y oculta el enlace durante la configuración. Selecciona la organización y la actividad de acceso a modelos.
2. Pon nombre a la actividad. Define límites y revisa modelos, horario y zona horaria. Al principio pueden estar disponibles todos los modelos autorizados durante todo el día. Espera a que se apliquen los cambios y prueba con un estudiante antes de mostrar el enlace.

**Ejemplo.** Para cubrir el máximo de 8.000 tokens de cada uno de los 25 estudiantes se necesitan 200.000 tokens compartidos. Un límite de 2.000 tokens por intervalo controla los picos. Empezar otro intervalo no repone el saldo total de la clase ni el personal.

## Estudiante · Conecta una herramienta autorizada {#learner}

Lee y acepta el aviso y solicita tu clave. Guárdala enseguida en el almacén de secretos de la herramienta. Copia de la actividad la dirección de la pasarela y el nombre exacto del modelo. Verifica el destino antes de pegar la clave. Prueba con una pregunta breve en un espacio vacío y revisa qué archivos adjunta la herramienta automáticamente.

## Docente · Revisa el consumo y el acceso {#support}

Comprueba primero el horario y los saldos. Revocar retira la clave. Si conserva el acceso, el estudiante puede pedir otra y el consumo anterior sigue contando. Bloquear suspende el uso e impide obtener otra clave hasta el desbloqueo. Revisa las operaciones pendientes. Nunca pidas la clave al estudiante.

[Configurar clientes](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/llm-access/student.md) · [Controles docentes](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/llm-access/instructor.md) · [Administración](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/installation/token-dealer.md)
