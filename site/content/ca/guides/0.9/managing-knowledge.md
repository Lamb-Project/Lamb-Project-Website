---
title: "Prepara els PDF i millora la recuperació"
description: "Tria com vols dividir una font, comprova una il·lustració i corregeix un fragment que ha perdut el context."
translationKey: v09-managing-knowledge
weight: 240
needs: "Una [base de coneixement](/ca/guides/0.9/knowledge/) que puguis editar i l’original per comparar."
result: "Pots resseguir la resposta fins a un fragment que conservi les condicions o excepcions de l’original."
---

## Tria un processador {#sources}

A [Ingesta de contingut](/ca/guides/0.9/knowledge/#ingest), fes servir `simple_ingest` per a text pla. Si falla la importació d’un vídeo, aconsegueix una transcripció autoritzada, comprova els noms de qui hi parla i puja el text.

Per a un PDF, prova `markitdown_plus_ingest` si està disponible. En aquesta versió preliminar tria `standard` i ajusta la llargada i el solapament. Comprova preguntes del principi, el mig i el final del document.

**Límits coneguts.** El [mode per pàgines](https://github.com/Lamb-Project/lamb/issues/654) pot desplaçar les referències una pàgina. El [mode per seccions](https://github.com/Lamb-Project/lamb/issues/655) pot ometre text i figures. Si ja has importat el PDF, contrasta’n una mostra abans de fer servir les citacions.

## Comprova les figures i les taules {#images}

1. Tria `basic` a `image_descriptions` per extreure les imatges en local amb el nom del fitxer com a etiqueta. En aquesta versió, `llm` envia les imatges a OpenAI. Comprova abans que tinguis permís.
2. [Cerca un peu de figura](/ca/guides/0.9/knowledge/#query). Comprova amb un compte d’estudiant que l’enllaç obre la imatge. Contrasta un valor d’una taula amb la capçalera i la unitat al PDF. Si han quedat separats, puja un extracte de text corregit.

## Corregeix una font {#update}

A **Fitxers**, el propietari pot fer servir **Edita la citació** per atribuir la font a tots els fragments. Si apareix **Regenera els fragments** i la regla de les quatre hores ha perdut el subjecte, augmenta la mida o el solapament. Mantén el solapament per sota de la mida. Regenera els fragments, repeteix la consulta i comprova que la regla i «mostres d’aigua» apareixen juntes.
