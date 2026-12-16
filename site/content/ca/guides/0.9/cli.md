---
title: "Fes servir Creator des de la línia d’ordres"
description: "Identifica les credencials adequades i consulta els recursos sense modificar-los."
translationKey: v09-cli
weight: 320
---

## Tria l’accés adequat {#choose}

- Per consultar els teus assistents des del terminal, fes servir la CLI de LAMB amb un compte de Creator que admeti contrasenya. Si només hi tens accés des del curs, continua a Creator o consulta les opcions de compte amb l’administració.
- Si una aplicació crida un assistent publicat, fes servir una [clau d’API limitada](/ca/guides/0.9/learning-tool/#key). Si un estudiant connecta un client extern a un model, fes servir l’[accés del curs a models](/ca/guides/0.9/llm-access/#learner).

## Instal·la aquesta versió {#install}

Des de la [còpia del codi corresponent](/ca/guides/0.9/installation/#fresh), amb Python 3.10 o posterior i `uv` a macOS o Linux, executa aquestes ordres al terminal. Pots fer servir una instal·lació existent sense engegar cap servidor local.

```sh
cd lamb-cli
uv venv .venv
source .venv/bin/activate
uv pip install --python .venv/bin/python -e .
lamb --help
```

## Comprova el servidor i el compte {#check}

Substitueix l’adreça d’exemple per l’adreça verificada de LAMB. Escriu la contrasenya només quan te la demani. Després de `whoami`, atura’t si la identitat és incorrecta. Compara un nom i un identificador amb Creator. Aquestes consultes deixen intactes els recursos docents.

```sh
lamb login --server-url https://lamb.example.edu
lamb whoami
lamb assistant list
lamb kb list
lamb template list
lamb logout
```

Consulta la [referència de la CLI d’aquesta versió](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/lamb-cli/README.md) abans d’automatitzar canvis. Mantén les credencials i els fitxers de sessió fora dels repositoris compartits.
