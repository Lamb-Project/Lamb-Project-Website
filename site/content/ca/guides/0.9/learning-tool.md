---
title: "Connecta una eina educativa a un assistent"
description: "Limita una clau de l’API de Creator als assistents previstos, prova la connexió i comprova el llançament des del campus."
translationKey: v09-learning-tool
weight: 310
---

Per a un xat de curs, [publica l’assistent](/ca/guides/0.9/publishing/) i configura l’activitat. Segueix aquesta guia si crees una aplicació amb interfície pròpia, per exemple un tutor seguit d’un formulari de reflexió.

## 1. Tria a què pot accedir l’aplicació {#key}

Demana que habilitin l’API de Creator a l’organització. Publica l’assistent de prova i obre la pàgina de claus d’API. Crea una clau amb una etiqueta clara i una caducitat. Selecciona només l’assistent necessari. Deixar la selecció buida pot incloure **tots els assistents publicats als quals tinguis accés en aquell moment**. Comprova la llista abans de confirmar.

Copia la clau quan es mostri i desa-la al magatzem de secrets del servidor de l’aplicació. Mantén-la fora del navegador i de la configuració del campus. La [clau d’accés a models](/ca/guides/0.9/llm-access/) d’un estudiant té una altra funció.

## 2. Verifica una petició {#verify}

Des del servidor, fes servir la clau com a testimoni de tipus Bearer. Demana `GET /v1/models` i comprova la llista. Fes servir l’`id` exacte de l’assistent com a `model` a `POST /v1/chat/completions`. Envia una pregunta innòcua. Si la llista és buida, revisa la publicació, la selecció de la clau i els permisos actuals del docent.

## 3. Prova l’eina independent {#tool}

La [plantilla d’aplicació](https://github.com/Lamb-Project/lamb-tool-template/tree/4ad73dc9e278c9a1da2d7f2095c92d96915a2614) té paràmetres propis d’LTI 1.1. Registra l’URL i les credencials de llançament de l’aplicació en un curs de prova. Comprova la selecció docent, la resposta de l’estudiant, la feina desada i l’escala de notes en tornar a carregar. Verifica la nota al campus. Retira la clau de prova en acabar.

[Exemple il·lustrat anterior amb la 0.8](/ca/guides/0.8/learning-tool/) · [Recursos de desenvolupament](/ca/developers/)
