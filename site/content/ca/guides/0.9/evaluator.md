---
title: "Dissenya i comprova un avaluador"
description: "Prova tres lliuraments ficticis abans que un model proposi una nota per a un estudiant."
translationKey: v09-evaluator
weight: 360
needs: "Una [rúbrica desada](/ca/guides/0.9/rubrics/) i exemples que ja hagis qualificat a mà."
result: "Pots comparar la proposta de l’assistent amb les teves notes i decidir si està a punt per fer-lo servir amb supervisió."
---

## Decideix què es puntua {#policy}

Fes servir la [rúbrica del tokenitzador](/ca/guides/0.9/rubrics/#create) i dona a LEGATUS l’enunciat exacte que veurà l’alumnat. Demana primer un esborrany.

> Ajuda’m a dissenyar un avaluador. L’enunciat és «Executa el tokenitzador. Inclou l’ordre, la sortida i una explicació del recompte». Fes servir la meva rúbrica Tokenizer_Lab. Abans de desar res, ensenya’m un comentari per a una resposta parcial.

Decideix la puntuació parcial, els arrodoniments i les excepcions. Si només hi ha la sortida, un comentari útil demana l’ordre que falta i una explicació. Després d’aprovar, comprova la [rúbrica seleccionada](/ca/guides/0.9/rubrics/#select). Evita copiar-la a les instruccions perquè no hi quedi una versió antiga quan l’editis.

## Compara tres resultats {#calibrate}

[Desa tres proves](/ca/guides/0.9/testing/#save) amb les valoracions esperades. Aquestes notes segueixen el [càlcul 60/40](/ca/guides/0.9/rubrics/#score) de l’exemple.

- **10/10**. Hi ha l’ordre, la sortida i l’explicació correcta.
- **3/10**. L’únic text és `Output: 2`. El comentari hauria d’identificar les dues omissions.
- **0/10**. «L’he executat» no aporta ordre, sortida ni explicació.

## Abans de qualificar {#review}

Compara cada criteri i la redacció encara que coincideixi el total. Si un nivell és ambigu, revisa’n la descripció i repeteix les tres proves. A [Avaluació supervisada](/ca/guides/0.9/supervised-assessment/#setup), envia l’enunciat un sol cop, prova un PDF fictici i revisa personalment la proposta abans de publicar la nota.
