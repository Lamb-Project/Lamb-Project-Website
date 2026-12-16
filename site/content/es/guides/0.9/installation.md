---
title: "Instala 0.9 o ensaya una actualización"
description: "Ejecuta la versión con chat nativo en una instalación limpia o verifica la migración en una copia restaurada antes de cambiar el servicio."
translationKey: v09-installation
weight: 160
needs: "Un servidor que administras y un entorno aparte para probar. Si LAMB ya está en servicio, parte de una copia verificada."
result: "El script de verificación confirma la revisión esperada. Puedes abrir el acceso y recuperar el servicio original si hace falta."
---

Esta guía corresponde a la [versión candidata 0.9 en `d6c85bdf`](https://github.com/Lamb-Project/lamb/tree/d6c85bdf54a0f55811dae7ba26eebc3315758cd5). Creator, el chat del alumnado y Evaluación supervisada comparten una dirección pública. No hace falta un servicio independiente de Open WebUI. **Si ya tienes LAMB, empieza por [ensayar la actualización](#upgrade).**

Hay tres interfaces que comprobar. El profesorado prepara asistentes en **Creator**. El alumnado entra desde el curso en el **chat** o en una evaluación. La base de conocimiento (KB) busca fragmentos para los asistentes. La biblioteca guarda los materiales.

## Instalación local nueva {#fresh}

Necesitas Python 3.9 o posterior, Git, Bash y Docker Compose V2. En un directorio vacío con un proyecto de Compose nuevo, ejecuta estas órdenes. Elige un proveedor autorizado o aplaza la elección. La configuración crea `.env` en la raíz. Protégelo y guarda una copia.

```sh
git clone https://github.com/Lamb-Project/lamb.git lamb-09-pilot
cd lamb-09-pilot
git checkout --detach d6c85bdf54a0f55811dae7ba26eebc3315758cd5
bash scripts/setup.sh
bash scripts/deploy-native.sh --expected-revision "$(git rev-parse HEAD)"
bash scripts/verify-deployment.sh --expected-revision "$(git rev-parse HEAD)"
```

Abre la dirección configurada (por defecto `http://localhost:9099`). Comprueba la revisión, las tres aplicaciones web y los servicios de conocimiento y biblioteca. Para clase, sigue las [instrucciones de HTTPS y proxy](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/installation/native-09.md#https) con un nombre de servidor accesible desde el campus y los navegadores. Verifica con el mismo proyecto, entorno y archivos de configuración.

## Ensaya la actualización {#upgrade}

1. Lee el [procedimiento de copia, conversión y restauración](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/native-student-chat-upgrade.md). Anota la revisión, configuración, volúmenes, registros y recuentos. Detén las escrituras para obtener una copia coherente de ambos almacenes y los archivos subidos. Conserva el servicio anterior y sus claves para poder volver atrás.
2. Verifica y restaura la copia en un entorno aislado. Conserva la dirección del administrador y configura `LAMB_ADMIN_EMAIL`, `LAMB_ADMIN_NAME` y `LAMB_ADMIN_PASSWORD`. Arranca la nueva versión sobre la copia, verifícala y detén la escritura antes de importar. Ejecuta primero la vista previa del conversor de chats. Revisa cada registro pendiente y cada correspondencia.
3. Compara transcripciones, adjuntos, permisos, entregas y notas. Prueba los enlaces existentes con cuentas docentes y de estudiantes que ya los usaban. Ensaya la restauración. Repite las comprobaciones en el cambio definitivo y conserva aparte los cambios posteriores si vuelves atrás.

[Configura la primera organización](/es/guides/0.9/first-administration/) · [Elige el enlace del campus](/es/guides/0.9/lti/) · [Guía de 0.8](/es/guides/0.8/installation/)
