---
title: "Use the Creator command line"
description: "Identify the right credentials and check your resources without changing them."
translationKey: v09-cli
weight: 220
needs: "A terminal, a LAMB address and a Creator account with a password."
result: "The command line identifies the right user and lists the same assistants as Creator."
---

## Choose the right access {#choose}

- To inspect your own assistants from a terminal, use the LAMB CLI with a Creator account that supports password login. If your only access is through the course, continue in Creator or ask the administrator about account options.
- For an application calling a published assistant, use a [scoped API key](/en/guides/0.9/learning-tool/#key).

## Install this version {#install}

From the [matching source checkout](https://github.com/Lamb-Project/lamb/tree/d6c85bdf54a0f55811dae7ba26eebc3315758cd5), with Python 3.10 or later and `uv` on macOS or Linux, run these commands in a terminal. No local LAMB server is needed to use an existing installation.

```sh
cd lamb-cli
uv venv .venv
source .venv/bin/activate
uv pip install --python .venv/bin/python -e .
lamb --help
```

## Check the server and account {#check}

Replace the example address with the verified LAMB address. Type your password only at the prompt. After `whoami`, stop if the identity is wrong. Compare a name and ID with Creator. These list commands leave the teaching resources unchanged.

```sh
lamb login --server-url https://lamb.example.edu
lamb whoami
lamb assistant list
lamb kb list
lamb template list
lamb logout
```

Consult the [CLI reference for this build](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/lamb-cli/README.md) before scripting changes. Keep credentials and session files out of shared repositories.
