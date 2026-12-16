---
title: "Connecta una eina educativa a un assistent"
description: "Limita una clau de l’API de Creator als assistents previstos, prova la connexió i comprova el llançament des del campus."
translationKey: v09-learning-tool
weight: 210
needs: "Una aplicació amb servidor, l’adreça d’un LAMB de proves i algú que pugui autoritzar l’ús del seu assistent publicat."
result: "El servidor veu només l’assistent acordat i rep una resposta fent servir l’identificador exacte."
---

El professorat prepara assistents en un espai de treball anomenat **Creator**. La teva aplicació cridarà un d’aquests assistents, amb les instruccions i les fonts que té assignades. Per gestionar recursos des d’un terminal, ves a la [línia d’ordres de Creator](/ca/guides/0.9/cli/).

## 1. Tria a què pot accedir l’aplicació {#key}

Demana que l’organització habiliti l’accés a l’API. Acorda un assistent de prova publicat i confirma’n l’identificador numèric amb el propietari. Amb un compte autoritzat de Creator, obre la pàgina de claus d’API. Afegeix-hi una etiqueta i caducitat, selecciona **només aquest assistent** i comprova la selecció. Deixar la llista buida pot incloure tots els assistents publicats a què té accés el compte en aquell moment.

Copia la clau al magatzem de secrets del servidor de l’aplicació quan aparegui. Mantén-la fora del navegador i la configuració del curs.

## 2. Verifica una petició {#verify}

Des del servidor envia `Authorization: Bearer <key>` a l’adreça verificada de LAMB en totes dues peticions. Comença per `GET /v1/models`. Comprova que `data` només contingui l’identificador acordat, per exemple `lamb_assistant.42`. Si surt un altre assistent, atura’t i revisa els permisos de la clau. Si la llista és buida, revisa la publicació i els permisos vigents.

Substitueix l’identificador de l’exemple pel que has obtingut. Envia aquest JSON a `POST /v1/chat/completions` i comprova la resposta a `choices[0].message.content`.

```json
{
  "model": "lamb_assistant.42",
  "stream": false,
  "messages": [
    {
      "role": "user",
      "content": "He recollit la mostra a les 10. Fins a quina hora la puc lliurar?"
    }
  ]
}
```

## 3. Opcional · Prova la integració amb un curs {#tool}

La [plantilla d’aplicació](https://github.com/Lamb-Project/lamb-tool-template/tree/4ad73dc9e278c9a1da2d7f2095c92d96915a2614) té paràmetres propis d’LTI 1.1. Registra l’URL i les credencials de llançament de l’aplicació en un curs de prova. Comprova la selecció docent, la resposta de l’estudiant, la feina desada i l’escala de notes en tornar a carregar. Verifica la nota al campus. Retira la clau de prova en acabar.

[Exemple il·lustrat anterior amb la 0.8](/ca/guides/0.8/learning-tool/) · [Recursos de desenvolupament](/ca/developers/)
