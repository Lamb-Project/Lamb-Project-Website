---
title: "Dona accés a models des de les eines de l’alumnat"
description: "Defineix el pressupost de la classe, dona claus individuals i distingeix entre blocar l’accés i revocar una clau."
translationKey: v09-llm-access
weight: 290
---

Per a una pràctica de programació amb l’editor de cada estudiant, tria l’activitat d’accés a models. Cada participant obté una clau personal de la passarel·la de la institució. Calen la passarel·la opcional i una assignació per al docent. Pots configurar-la sense publicar cap assistent.

## Docent · Limita la primera sessió {#teacher}

1. Pregunta quins models, eines i dades estan permesos. Afegeix l’[eina del curs](/ca/guides/0.9/lti/) i amaga l’enllaç durant la configuració. Tria l’organització i l’activitat d’accés a models.
2. Posa nom a l’activitat. Fixa límits i revisa models, horari i fus horari. Inicialment poden estar disponibles tots els models autoritzats durant tot el dia. Espera que s’apliquin els canvis i prova-ho amb un estudiant abans de mostrar l’enllaç.

**Exemple.** Per cobrir el màxim de 8.000 tokens de cadascun dels 25 estudiants calen 200.000 tokens compartits. Un límit de 2.000 tokens per interval controla els pics. Començar un altre interval no reposa el saldo total de la classe ni el personal.

## Estudiant · Connecta una eina autoritzada {#learner}

Llegeix i accepta l’avís i demana la clau. Desa-la de seguida al magatzem de secrets de l’eina. Copia de l’activitat l’adreça de la passarel·la i el nom exacte del model. Verifica la destinació abans d’enganxar la clau. Prova una pregunta breu en un espai buit i revisa quins fitxers adjunta l’eina automàticament.

## Docent · Revisa el consum i l’accés {#support}

Comprova primer l’horari i els saldos. Revocar retira la clau. Si conserva l’accés, l’estudiant en pot demanar una altra i el consum anterior continua comptant. Blocar suspèn l’ús i impedeix obtenir una altra clau fins al desblocatge. Revisa les operacions pendents. No demanis mai la clau a l’estudiant.

[Configuració dels clients](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/llm-access/student.md) · [Controls docents](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/llm-access/instructor.md) · [Administració](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/installation/token-dealer.md)
