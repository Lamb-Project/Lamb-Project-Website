---
title: "Da a cada conversación sus propios valores con los filtros del prompt"
description: "Escribe marcadores como {{RANDOM:25-70}} en las instrucciones de un asistente para que cada conversación reciba sus propios números: otro cliente, otro presupuesto u otro ejercicio para cada estudiante, fijo durante toda la conversación."
translationKey: v09-prompt-filters
weight: 2
---

**Para docentes.** Un filtro del prompt rellena valores en las instrucciones de un asistente cuando empieza una conversación. Con el filtro que incluye LAMB 0.9, escribes `{{RANDOM:25-70}}` en el prompt del sistema y cada conversación nueva recibe su propio número entero entre 25 y 70. El número se mantiene durante toda esa conversación.

Las capturas son reales, de la versión candidata 0.9, con una organización y un docente inventados. Muestran la interfaz en inglés; los nombres de esta guía son los de la interfaz en español. [Sobre las capturas](#screenshots).

## Para qué sirve {#uses}

- **Un juego de rol con un caso distinto cada vez.** Los estudiantes entrevistan a un cliente: a uno le toca una panadería con 4 empleados y 46.000 euros; al siguiente, 11 empleados y 30.000 euros.
- **Un ejercicio con datos distintos para cada estudiante.** El mismo problema con otros datos, para que no puedan copiar una sola respuesta.
- **Un caso práctico con otro punto de partida.** Un presupuesto, un plazo o un tamaño de población, sorteados dentro de los límites que elijas.

## Antes de empezar {#before-you-start}

- Tu institución usa **LAMB 0.9**.
- Puedes editar el asistente en LAMB Creator. El filtro está en el **Modo Avanzado** del formulario del asistente.

## Añade un filtro del prompt {#add}

1. Abre el asistente y su pestaña **Editar**, o **Crear Asistente** para uno nuevo. Activa **Modo Avanzado**. A la derecha aparece el panel **Filtros del prompt**.
2. En **Prompt del Sistema**, escribe un marcador allí donde vaya cada valor: `{{RANDOM:mínimo-máximo}}`. Por ejemplo:

   ```text
   You play the owner of a small bakery who wants a web shop. Students interview you
   to find out what you need. Stay in role and answer only what you are asked.

   Your facts for this conversation: you have {{RANDOM:3-12}} employees, a budget of
   {{RANDOM:25-70}} thousand euros, and you need the shop running in {{RANDOM:2-9}} months.
   Do not say that these values were assigned to you.
   ```

3. En **Filtros del prompt**, elige **Añadir enteros aleatorios**. El filtro aparece en la lista como **1. Enteros aleatorios**, marcado.
4. Elige **Ver ejemplo**. El panel muestra las instrucciones con un sorteo posible. La vista previa no cambia nada: las instrucciones que escribiste y las conversaciones reales quedan igual.
5. Guarda el asistente (**Guardar Cambios**, o el botón de creación si es nuevo).

{{< capture src="/images/guides/0.9/prompt-filters-editor.png" alt="Editor del asistente en Advanced Mode: el prompt del sistema de un juego de rol con la propietaria de una panadería, con tres marcadores RANDOM, y a la derecha el panel Prompt filters con un filtro Random integers y una muestra en la que los marcadores pasaron a 4, 46 y 8" caption="La propietaria de la panadería a la que entrevistar. La muestra de la derecha es un sorteo posible. LAMB 0.9, datos inventados." >}}

{{< capture src="/images/guides/0.9/prompt-filters-panel.png" alt="El panel Prompt filters solo: la explicación, la sintaxis del marcador, el filtro Random integers marcado con Move up, Move down y Remove, los botones Add random integers y Preview sample, y el texto de muestra" caption="El panel Prompt filters. La muestra no se guarda en ningún sitio." >}}

## Las reglas {#rules}

- **El marcador va en el prompt del sistema.** Un marcador en la plantilla del prompt, o en el prompt del sistema de un asistente sin el filtro, llega al modelo tal como está escrito.
- **Solo números enteros.** Los dos límites están incluidos, pueden ser negativos y pueden escribirse en cualquier orden: `{{RANDOM:70-25}}` funciona igual que `{{RANDOM:25-70}}`.
- **Cada marcador sortea su propio número.** Dos marcadores con los mismos límites pueden dar dos números distintos. No hay manera de repetir un valor sorteado en dos lugares.
- **Los valores se sortean al empezar la conversación y no cambian durante ella.** LAMB guarda las instrucciones con sus valores para esa conversación y las usa en cada mensaje.
- **Una conversación nueva sortea de nuevo,** también para el mismo estudiante.
- **El asistente puede decir los valores si se lo piden.** Vienen de una fuente aleatoria segura, de modo que nadie puede predecirlos, pero no son secretos. Indica al asistente en las instrucciones cómo tratarlos, como hace el ejemplo con su última frase.
- **Un cambio se aplica a las conversaciones que empiezan después.** Una conversación ya en curso conserva las instrucciones con las que empezó.
- **Límites.** Como máximo 100 marcadores, instrucciones de hasta 100.000 caracteres y límites entre menos y más un billón. Un marcador que LAMB no puede leer impide guardar, con el mensaje "Invalid random marker. Use {{RANDOM:minimum-maximum}} with integer bounds."

## Compruébalo antes de que lo usen los estudiantes {#check}

1. Pulsa **Ver ejemplo** varias veces: cada sorteo debe dar un caso que aceptarías.
2. En la pestaña **Chat** del asistente, empieza dos conversaciones nuevas y pregunta por los valores: deben ser distintos entre las dos conversaciones y mantenerse dentro de cada una.
3. En **Tests**, cada ejecución de prueba sortea sus propios valores. Escribe respuestas esperadas que valgan para cualquier valor del intervalo, por ejemplo "usa el presupuesto que se le dio y no lo cambia durante la entrevista" en lugar de un número.

## Con LAMB LEGATUS o la línea de comandos {#legatus-cli}

- **LAMB LEGATUS:** pídeselo, por ejemplo: "Activa los valores aleatorios en client_interview". Propone el cambio y espera tu aprobación. "Desactiva los valores aleatorios" funciona igual.
- **Línea de comandos:** `lamb assistant create` y `lamb assistant update` aceptan `--random-filter` para activar el filtro y `--no-random-filter` para desactivarlo, y `lamb assistant preview-filters` muestra un sorteo posible, como **Ver ejemplo**:

  ```text
  lamb assistant update 42 --system-prompt 'Client age: {{RANDOM:25-70}}' --random-filter
  lamb assistant update 42 --no-random-filter
  lamb assistant preview-filters 42
  ```

## Lo que todavía no hace {#limits}

- **Los números enteros aleatorios son el único filtro** en la 0.9. La lista está pensada para admitir otros tipos más adelante.
- **No puedes ver qué valores le tocaron a un estudiante.** Ninguna pantalla muestra los valores de una conversación.
- **Dos opciones del chat de los estudiantes deben estar desactivadas.** Los chats temporales y un prompt del sistema personal definido por el estudiante acaban en un error con los asistentes. Tu administrador desactiva los dos permisos en la administración del chat de los estudiantes ([notas de la versión](/es/releases/0.9/#upgrade-notes)).
- **Los programas que llaman directamente a LAMB** deben conservar la conversación, o las instrucciones ya fijadas, de un mensaje al siguiente ([notas de la versión](/es/releases/0.9/#prompt-lifecycle)).

**Resultado esperado:** tu asistente da a cada conversación nueva sus propios valores, los valores se mantienen dentro de una conversación y has comprobado que cada sorteo da un caso aceptable.

## Sobre las capturas {#screenshots}

Las imágenes son capturas reales de LAMB 0.9 (etiqueta de versión `v0.9-dev.1`), tomadas el 29 de noviembre de 2026 en un despliegue de prueba con la rama de desarrollo. La organización, el docente y el asistente son inventados. La captura no envió nada a ningún modelo.
