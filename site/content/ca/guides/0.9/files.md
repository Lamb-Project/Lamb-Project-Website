---
title: "Dona un fitxer de referència a un assistent"
description: "Tria entre una referència i una col·lecció amb cerca. Revisa, substitueix i elimina els teus fitxers."
translationKey: v09-files
weight: 80
---

## Decideix quant ha de llegir el model {#choose}

Si un protocol breu de laboratori afecta totes les respostes, envia una referència amb cada pregunta. Si tens un manual amb molts temes, [cerca fragments concrets](/ca/guides/0.9/knowledge/#query). Per a un [adjunt de l’estudiant](/ca/guides/0.9/student-chat/#files), obre la conversa. Cada fitxer té un públic diferent.

## Comprova el PDF abans de desar {#attach}

1. Crea un assistent. A **Mode avançat**, tria **Single file RAG** (`single_file_rag`) a les opcions de recuperació. Conserva `{context}` per a la referència i `{user_input}` per a la pregunta a la [plantilla](/ca/guides/0.9/templates/#placeholders).
2. Puja un PDF amb text seleccionable o tria una referència existent. També s’admeten TXT, Markdown, JSON i DOCX. Aplica reconeixement de text als escanejos. Si hi ha un diagrama, descriu-lo o fes servir una imatge amb un model amb visió.
3. Desa i pregunta pel termini exacte. Contrasta la resposta amb el PDF. Qui faci servir l’assistent pot veure el que citi. Fes servir només fonts que puguis compartir amb aquell públic i aquell model.

## Revisa o substitueix un fitxer {#manage}

Obre **Fonts de Coneixement → Els meus fitxers**. Cerca pel nom i prem **Visualitza**. En un PDF comprova el text extret. **Baixa** recupera l’original. La previsualització pot ser més curta que el fitxer.

{{< capture src="/en/guides/0.9/img/reference-preview.png" alt="Text extret d’un PDF breu a Els meus fitxers." caption="L’exemple només conté «Study trees.». Comprova les equacions, les xifres i les unitats del teu fitxer." >}}

Per canviar un PDF o una imatge, puja’n un altre amb un nom diferent, selecciona’l a l’assistent i repeteix la prova. Conserva l’anterior fins que canviïs totes les referències. L’eliminació és definitiva i pot trencar enllaços.

Els [límits de la referència](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/single-file-sources.md#limits) són 100.000 caràcters extrets o 25 megapíxels. L’organització i el model poden imposar límits inferiors.
