---
title: "Cerca fragments en una base de coneixement"
description: "Puja una nota, recupera una frase i connecta la base de coneixement a un assistent nou."
translationKey: v09-knowledge
weight: 230
needs: "Una nota breu, permís per indexar-la i pràctica amb [assistents d’un fitxer](/ca/guides/0.9/files/)."
result: "La consulta retorna la norma i el fitxer d’origen. El tutor nou pot aplicar-la en una altra conversa."
---

El [tutor d’un fitxer](/ca/guides/0.9/files/) llegeix tota una nota. Per a textos llargs, una **base de coneixement** és una col·lecció on LAMB pot cercar. Divideix els documents en fragments i n’envia una selecció amb la pregunta. És una forma de generació augmentada per recuperació (RAG).

## 1. Prepara una font {#note}

Desa aquesta frase en un fitxer de text sense format anomenat `field-course.txt`. Deixa’n fora el preu de l’equip de recanvi. Et servirà per a [la segona prova](/ca/guides/0.9/testing/).

> Les mostres d’aigua han d’arribar al laboratori en un màxim de quatre hores.

## 2. Crea i omple la base de coneixement {#ingest}

1. Ves a **Fonts de Coneixement → Bases de Coneixement → Crear Base de Coneixement**. Posa-hi `Field course`, afegeix una descripció i confirma. En aquest exemple es desa com a `field_course`.
2. Obre-la i tria **Incorpora contingut**. Selecciona el fitxer i un processador de text com ara `simple_ingest`. Prem **Puja el fitxer** una vegada.
3. A **Fitxers**, espera que s’acabi el processament. Si falla, revisa el detall de la tasca i comprova que el processador admet el format abans de tornar-ho a provar.

{{< capture src="/en/guides/0.9/img/knowledge-ingest.png" alt="Fitxer field-course.txt amb el processador simple_ingest." caption="Els processadors disponibles depenen de la instal·lació." >}}

## 3. Cerca la frase {#query}

Obre **Consulta**, escriu «mostres d’aigua» i prem **Envia la consulta**. Comprova el nom del fitxer i la regla de les quatre hores. Una puntuació de similitud alta tota sola no indica si el fragment respon a la pregunta.

{{< capture src="/en/guides/0.9/img/knowledge-query.png" alt="La consulta retorna la regla de les quatre hores de field-course.txt." caption="Aquí veus el text recuperat abans que respongui el model." >}}

## 4. Fes-la servir en un assistent {#attach}

Crea un altre assistent, per exemple `Field_library`. Reutilitza [les instruccions del tutor](/ca/guides/0.9/files/#attach). Abans de desar, tria **Simple Rag** i marca `field_course`. Conserva `{context}` per als fragments i `{user_input}` per a la pregunta. [Repeteix les proves](/ca/guides/0.9/testing/#questions) i compara les respostes.

{{< capture src="/ca/guides/0.9/img/assistant-field.png" alt="Field_tutor amb descripció, instruccions i el model per defecte seleccionat." caption="S’ha triat Simple Rag i s’ha marcat la casella field_course." >}}
