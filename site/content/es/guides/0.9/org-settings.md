---
title: "Comprueba tu organización y elige su modelo"
description: "Entra con la cuenta que te ha dado el administrador del sistema. Comprueba un modelo antes de invitar a docentes."
translationKey: v09-org-settings
weight: 130
needs: "La dirección de una instalación de LAMB en funcionamiento y una cuenta de administración de la organización. Pide ambas cosas a quien gestiona LAMB."
result: "Vuelve a abrir la configuración. Sigue seleccionado el modelo autorizado y sabes qué materiales docentes puede recibir."
---

## Entra en el centro correcto {#open}

Abre la dirección de LAMB que te ha dado tu institución. Entra en **Creator**, el espacio donde el profesorado prepara asistentes. Mira el nombre que figura bajo el tuyo. Esa es la **organización** cuyo profesorado, herramientas y consumo gestionas. En el ejemplo es Campus Nord. Si el nombre no coincide o falta **Admin Org**, confirma tu cuenta con el administrador del sistema antes de cambiar nada.

## Define un modelo predeterminado {#models}

El modelo es el servicio que genera respuestas. Averigua qué servicio autoriza tu institución para el material que enviarán docentes y estudiantes.

Entra en **Admin Org → Settings → API**. Revisa el proveedor autorizado, la dirección del servidor y las credenciales. Si el centro aún no tiene conexión, configúrala con quien administra el sitio. Comprueba la conexión y habilita al menos un modelo en **Manage Models**. Si la lista está vacía, comprueba que LAMB pueda llegar al proveedor y leer su lista de modelos.

En **Modelo predeterminado global**, selecciona el proveedor y después uno de sus modelos habilitados. Pulsa **Commit Changes** y vuelve a entrar para comprobarlo. Se usará este modelo en la organización cuando no se pida otro.

{{< capture src="/es/guides/0.9/img/first-model.png" alt="Los campos de proveedor y modelo muestran openai y gpt-4o." caption="Son valores de un simulador local. Elige un proveedor autorizado para los materiales que se enviarán." >}}

## Antes de habilitar otros servicios {#services}

- **Asistente o evaluador.** Define un modelo predeterminado y, si conviene, uno rápido. Si falta el rápido o se deshabilita el modelo específico, la siguiente petición puede ir al predeterminado. Comprueba que pueda recibir los mismos documentos, incluidos los PDF de evaluación.
- **LAMB LEGATUS.** Revisa su proveedor y modelo y luego el modelo de traducción opcional. Pulsa **Guardar configuración de LAMB LEGATUS**. Comprueba también qué servicio explica las aprobaciones. El contenido del curso puede conservar nombres e identificadores.
- **Multimedia y fuentes.** Revisa por separado la extracción de imágenes, la transcripción y la indexación. Aunque el chat sea local, estos servicios pueden ejecutarse en otro lugar.

## Habilita las funciones necesarias {#tools}

Empieza por las herramientas que requiere la prueba. En **Settings → General**, comprueba si el profesorado puede crear equipos y qué importaciones de biblioteca están disponibles. Aclara qué materiales pueden compartirse. Deja el acceso opcional a datos de Moodle y las claves de modelos para estudiantes para pruebas separadas. El enlace normal del curso funciona de forma independiente.

## Comprueba un límite de publicación {#limits}

En **Cuotas de publicación**, compara el límite de la organización con el número de asistentes publicados por el docente y cualquier excepción individual. Antes de cambiarlo, comprueba cuáles se usan en cursos. Retirar un recurso activo puede interrumpir una clase. La cuota cuenta asistentes. El consumo de tokens tiene controles propios.
