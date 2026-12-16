---
title: "Crea el primer assistent"
description: "Dona una sola tasca a l’assistent. Comprova què fa quan l’estudiant omet una dada important."
translationKey: v09-first-assistant
weight: 20
needs: "[Entra a Creator](/ca/guides/0.9/start-here/) amb l’organització on fas classe. El fitxer del curs pot esperar."
result: "Pots tornar a obrir `Field_coach` i fer que pregunti l’hora. Saps quina instrucció canviar si s’inventa el termini."
---

## Fes que pregunti per la dada que falta {#create}

Un **assistent** és un xat que prepares amb una finalitat. Imagina que un estudiant ha recollit aigua per al laboratori. Abans de calcular a quina hora l’ha de lliurar, què li hauria de preguntar l’assistent?

1. A **Assistents d’Aprenentatge**, prem **Crear Assistent**. Escriu `Field_coach` com a nom i «Planifica la recollida d’una mostra.» com a descripció.
2. El **Prompt del Sistema** conté les instruccions que seguirà l’assistent. Substitueix l’exemple per aquest text.

> Ajuda’m a planificar el lliurament d’una mostra d’aigua. Pregunta’m a quina hora l’he recollida. Si no et dono cap termini, demana’m la norma del laboratori. No te la inventis.

## Fes servir el model de l’organització {#model}

El **model** genera les respostes. Deixa seleccionat **Model per defecte**. A **Processador RAG**, tria **No Rag**. Així LAMB deixa els fitxers del curs fora d’aquesta primera prova.

A **Plantilla de Prompt**, substitueix tot l’exemple per `{user_input}`, incloses les claus. És on LAMB posa el missatge de l’estudiant. Així evites que les instruccions de l’exemple influeixin en la conversa.

{{< capture src="/ca/guides/0.9/img/teacher-coach.png" alt="Field_coach amb No Rag, el model per defecte i una plantilla que només inclou el missatge." caption="Revisa tots dos quadres de text abans de desar." >}}

{{% details title="Més endavant, si necessites un altre model" closed="true" %}}

- **Model per defecte** segueix la tria de l’organització. Si l’administrador la canvia, pot afectar la resposta següent.
- **Model ràpid** fa servir l’opció ràpida de l’organització. Si no està configurada, LAMB fa servir el model per defecte i conserva la preferència.
- Per triar proveïdor i model, activa **Mode Avançat → Model específic**. Si l’organització desactiva aquell model, les peticions poden passar al model per defecte. Llegeix l’avís quan editis l’assistent. Si deses el canvi, quedarà seleccionat el model per defecte.

{{% /details %}}

## Prova’l tu {#try}

Prem **Desar**. Obre l’assistent des d’**Assistents d’Aprenentatge** i entra a **Xat**. Escriu aquest missatge com si fossis un estudiant.

> Tinc una mostra d’aigua.

T’ha preguntat l’hora? Prova d’afegir-hi «A les 10». L’assistent encara no té la norma del laboratori. Si s’inventa un termini, precisa la instrucció, desa i obre un **xat nou** (**Chat History → New**). La conversa anterior manté les instruccions inicials. Deixa aquest assistent sense publicar.
