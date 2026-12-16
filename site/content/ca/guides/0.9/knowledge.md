---
title: "Afegeix i comprova els materials del curs"
description: "Puja una nota, recupera una frase i connecta la base de coneixement a un assistent nou."
translationKey: v09-knowledge
weight: 20
---

Amb la generació augmentada per recuperació (RAG), LAMB cerca fragments a les fonts i els inclou a la petició al model. Comença amb una frase que puguis comprovar. Fes servir només material autoritzat per als serveis d’indexació i els models de la institució.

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

[Crea el tutor](/ca/guides/0.9/first-assistant/). Abans de desar, tria **Simple Rag** i marca `field_course`. Comprova que la plantilla inclou `{context}` per als fragments i `{user_input}` per a la pregunta. Si ja has desat l’assistent amb **No Rag**, crea’n un altre. El processador queda blocat en editar.
