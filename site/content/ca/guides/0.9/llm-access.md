---
title: "Dona accés a models des de les eines de l’alumnat"
description: "Defineix el pressupost de la classe, dona claus individuals i distingeix entre blocar l’accés i revocar una clau."
translationKey: v09-llm-access
weight: 320
needs: "Un curs que puguis editar, una assignació d’ús i l’eina que farà servir l’alumnat."
result: "Has comprovat una consulta, l’efecte en el saldo i com aturar l’accés."
---

Per a una pràctica de programació amb l’editor de cada estudiant, tria l’activitat d’accés a models. Cada participant obté una clau personal de la passarel·la de la institució. Calen la passarel·la opcional i una assignació per al docent. Pots configurar-la sense publicar cap assistent.

## Docent · Limita la primera sessió {#teacher}

1. Pregunta quins models, eines i dades estan permesos. Afegeix l’[eina del curs](/ca/guides/0.9/start-here/#roles) i amaga l’enllaç durant la configuració. Tria l’organització i l’activitat d’accés a models.
2. Posa nom a l’activitat. Fixa límits i revisa models, horari i fus horari. Inicialment poden estar disponibles tots els models autoritzats durant tot el dia. Espera que s’apliquin els canvis i prova-ho amb un estudiant abans de mostrar l’enllaç.

**Exemple.** Per cobrir el màxim de 8.000 tokens de cadascun dels 25 estudiants calen 200.000 tokens compartits. Un límit de 2.000 tokens per interval controla els pics. Començar un altre interval no reposa el saldo total de la classe ni el personal.

## Dona a la classe l’enllaç correcte {#learner}

Dona a l’alumnat l’enllaç a l’activitat i les [instruccions per obtenir la clau personal](/ca/guides/0.9/student-key/). Indica l’aplicació autoritzada, el model del curs i quins treballs poden enviar. Comprova una consulta breu amb un compte de prova matriculat.

## Docent · Revisa el consum i l’accés {#support}

Comprova primer l’horari i els saldos. Revocar retira la clau. Si conserva l’accés, l’estudiant en pot demanar una altra i el consum anterior continua comptant. Blocar suspèn l’ús i impedeix obtenir una altra clau fins al desblocatge. Revisa les operacions pendents. No demanis mai la clau a l’estudiant.

[Controls docents](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/llm-access/instructor.md)
