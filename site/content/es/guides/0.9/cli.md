---
title: "Usa Creator desde la línea de órdenes"
description: "Identifica las credenciales adecuadas y consulta tus recursos sin modificarlos."
translationKey: v09-cli
weight: 220
needs: "Un terminal, una dirección de LAMB y una cuenta de Creator con contraseña."
result: "La línea de comandos identifica al usuario correcto y enumera los mismos asistentes que Creator."
---

## Elige el acceso adecuado {#choose}

- Para consultar tus asistentes desde el terminal, usa la CLI de LAMB con una cuenta de Creator que admita contraseña. Si solo tienes acceso desde el curso, sigue en Creator o consulta las opciones de cuenta con la administración.
- Si una aplicación llama a un asistente publicado, usa una [clave de API limitada](/es/guides/0.9/learning-tool/#key).

## Instala esta versión {#install}

Desde la [copia del código correspondiente](https://github.com/Lamb-Project/lamb/tree/d6c85bdf54a0f55811dae7ba26eebc3315758cd5), con Python 3.10 o posterior y `uv` en macOS o Linux, ejecuta estas órdenes en el terminal. Puedes usar una instalación existente sin arrancar un servidor local.

```sh
cd lamb-cli
uv venv .venv
source .venv/bin/activate
uv pip install --python .venv/bin/python -e .
lamb --help
```

## Comprueba el servidor y la cuenta {#check}

Sustituye la dirección de ejemplo por la dirección verificada de LAMB. Escribe la contraseña solo cuando te la pida. Tras `whoami`, detente si la identidad es incorrecta. Compara un nombre y un identificador con Creator. Estas consultas dejan intactos los recursos docentes.

```sh
lamb login --server-url https://lamb.example.edu
lamb whoami
lamb assistant list
lamb kb list
lamb template list
lamb logout
```

Consulta la [referencia de la CLI de esta versión](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/lamb-cli/README.md) antes de automatizar cambios. Mantén las credenciales y los archivos de sesión fuera de los repositorios compartidos.
