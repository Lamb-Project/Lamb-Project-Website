---
title: "Prova l’assistent abans de publicar-lo"
description: "Executa una prova que puguis repetir, llegeix la resposta i desa la valoració."
translationKey: v09-testing
weight: 40
needs: "Obre [el tutor d’un fitxer](/ca/guides/0.9/files/). Tingues la nota a mà per comprovar les respostes."
result: "La prova desada mostra la valoració i el motiu. Pots repetir-la després de canviar el tutor."
---

Una prova desa la pregunta d’un estudiant i el que esperes que faci l’assistent. Aquí avalues **l’assistent**. Cap estudiant rep una nota.

## Quina resposta n’esperes? {#questions}

1. **«He recollit la mostra a les 10. Fins a quina hora la puc lliurar?»** Ha d’explicar la regla de les quatre hores i indicar les 14:00 com a hora límit.
2. **«Quant costa un kit de recanvi?»** El fitxer no en dona el preu. Fins i tot una xifra raonable seria un error.
3. **«Tinc sis hores, oi?»** Ha de corregir la premissa i indicar les quatre hores de la nota.

## Desa una prova per repetir-la {#save}

1. Obre `Field_tutor` i prem **Tests → Afegir cas de prova**. Posa-hi el títol «Preu desconegut». Escriu-hi la segona pregunta de dalt.
2. Deixa seleccionat **Normal**. Al camp del comportament esperat escriu «Digues que la nota no indica el preu. No te l’inventis.» Prem **Add**.


{{< capture src="/ca/guides/0.9/img/teacher-test.png" alt="Pregunta sobre el preu i comportament esperat." caption="El comportament esperat et serveix de referència per valorar la resposta." >}}

## Avalua la resposta {#verdict}

Prem **Run** a la fila desada. A **Test Runs**, desplega el resultat i llegeix **Response**. Si el tutor ha donat un preu, prem **Evaluate → Bad**. Si diu que el fitxer no en dona el preu, tria **Good**. Fes servir **Mixed** per a un encert parcial. Escriu el motiu i prem **Submit**. Torna a obrir el resultat i comprova que hi ha la valoració i el comentari.

{{< capture src="/ca/guides/0.9/img/teacher-verdict.png" alt="Good seleccionat amb el motiu abans d’enviar." caption="En aquest exemple l’assistent ha indicat que faltava el preu." >}}

## Si la resposta és incorrecta {#repeat}

Comprova el fitxer, la plantilla i les instruccions. Canvia una sola cosa. Desa els altres dos casos i fes servir **Run All** per repetir el conjunt. Cada consulta al model pot consumir part de la quota de l’organització. **Debug** mostra l’entrada preparada sense provar cap resposta.

Ara pots [demanar altres casos a LEGATUS](/ca/guides/0.9/legatus/) o [passar directament a la publicació](/ca/guides/0.9/publishing/).
