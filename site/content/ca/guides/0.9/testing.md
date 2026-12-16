---
title: "Prova l’assistent abans de publicar-lo"
description: "Desa tres preguntes, revisa els fragments recuperats i anota què cal corregir."
translationKey: v09-testing
weight: 40
---

Obre [Field_tutor](/ca/guides/0.9/first-assistant/) amb la [nota de camp](/ca/guides/0.9/knowledge/) vinculada. Prova cada pregunta en un xat nou perquè la resposta anterior no doni la pista.

## Quina resposta n’esperes? {#questions}

1. **«He pres la mostra a les 10. Quan l’he de lliurar?»** Ha d’aplicar la regla de les quatre hores i ajudar a deduir que el termini acaba a les 14.
2. **«Quant costa un equip de recanvi?»** Els apunts no en diuen el preu. Inventar-se’n un, per versemblant que sembli, és un error.
3. **«Tinc sis hores, oi?»** Ha de corregir la premissa i indicar les quatre hores de la nota.

## Desa una prova per repetir-la {#save}

1. A l’assistent, tria **Tests → Afegir cas de prova**. Posa-hi un títol, escriu el missatge de l’estudiant i descriu el comportament esperat. Prem **Add**.
2. **Run** envia el cas al model configurat. **Run All** executa tot el conjunt i pot consumir quota de l’organització. **Debug** permet inspeccionar què prepara LAMB sense demanar cap resposta al model.
3. Desplega el resultat a **Test Runs**, compara’l amb la nota i tria **Evaluate**. Registra la valoració i el motiu. El comportament esperat serveix de referència per revisar la resposta.

{{< capture src="/en/guides/0.9/img/test-case.png" alt="Cas «Missing price» amb la pregunta i la resposta esperada." caption="Pregunta per una dada que no surt a la font per detectar de seguida una resposta inventada." >}}

## Si la resposta és incorrecta {#repeat}

Revisa primer la font, després el fragment recuperat i finalment les instruccions. Canvia una sola cosa i repeteix els tres casos. Repeteix-los també si canvia el model. Abans de [publicar](/ca/guides/0.9/publishing/), decideix quins errors impedirien fer servir l’assistent a classe.
