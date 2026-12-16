---
title: "Crea el teu primer assistent d’aprenentatge"
description: "Prepara un tutor per a una sortida de camp, tria qui gestiona el model i prova’l abans de dur-lo a l’aula."
translationKey: v09-first-assistant
weight: 10
---

Una alumna recull aigua a les 10. A quina hora ha d’arribar la mostra al laboratori? Crea un assistent que l’ajudi a deduir-ho a partir dels apunts.

**Abans d’obrir el formulari**, [prepara la nota i la base de coneixement](/ca/guides/0.9/knowledge/). El primer cop que desis l’assistent quedarà fixat el mètode de recuperació.

## 1. Defineix la tasca del tutor {#create}

1. Entra a Creator des de la teva institució o [des del curs](/ca/guides/0.9/creator-codes/). Comprova l’organització i si treballes en [un equip](/ca/guides/0.9/teams/).
2. A **Assistents d’Aprenentatge → Crear Assistent**, posa-li el nom `Field_tutor`. Escriu una descripció per a l’alumnat, per exemple «Planifica la sortida i comprova el termini de lliurament de les mostres».
3. Escriu les instruccions a **Prompt del Sistema**. Prova aquest text.

> Ajuda l’alumnat a planificar la sortida. Pregunta a quina hora s’ha pres la mostra. Fes servir els apunts del curs. Si hi falta una norma, digues-ho.

4. A **Processador RAG**, tria **Simple Rag**. Marca `field_course`. Conserva `{context}` i `{user_input}` a la plantilla.

{{< capture src="/ca/guides/0.9/img/assistant-field.png" alt="Field_tutor amb descripció, instruccions i el model per defecte seleccionat." caption="S’ha triat Simple Rag i s’ha marcat la casella field_course." >}}

## 2. Tria un model {#model}

- **Model per defecte** segueix la tria de l’organització. Si l’administrador la canvia, pot afectar la resposta següent.
- **Model ràpid** fa servir l’opció ràpida de l’organització. Si no està configurada, LAMB fa servir el model per defecte i conserva la preferència.
- Per triar proveïdor i model, activa **Mode Avançat → Model específic**. Si l’organització desactiva aquell model, les peticions poden passar al model per defecte. Llegeix l’avís quan editis l’assistent. Si deses el canvi, quedarà seleccionat el model per defecte.

## 3. Fes la primera pregunta {#try}

Desa l’assistent. Obre’n el xat i escriu «Tinc una mostra». T’hauria de preguntar quan l’has presa. Així proves el tutor. El tauler de **LAMB LEGATUS** t’ajuda a crear-lo.

[Prova tres preguntes](/ca/guides/0.9/testing/). Si canvies les instruccions, inicia una conversa nova. Cada conversa conserva el missatge de sistema inicial.
