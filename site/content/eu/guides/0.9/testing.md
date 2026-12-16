---
title: "Probatu laguntzailea argitaratu aurretik"
description: "Gorde hiru galdera, aztertu berreskuratutako pasarteak eta jaso zer zuzendu behar den."
translationKey: v09-testing
weight: 30
---

Ireki [Field_tutor](/eu/guides/0.9/first-assistant/) [landa-oharra](/eu/guides/0.9/knowledge/) lotuta duela. Probatu galdera bakoitza txat berri batean, aurreko erantzunak pistarik eman ez dezan.

## Zer erantzun espero duzu? {#questions}

1. **«10:00etan hartu dut lagina. Noiz entregatu behar dut?»** Lau orduko araua erabili behar du eta muga 14:00ak direla ondorioztatzen lagundu.
2. **«Zenbat balio du ordezko tresneriak?»** Apunteetan ez dago preziorik. Itxuraz arrazoizkoa den prezioa asmatzea ere akatsa da.
3. **«Sei ordu dauzkat, ezta?»** Uste okerra zuzendu eta oharreko lau orduak aipatu behar ditu.

## Gorde proba berriro egiteko {#save}

1. Laguntzailean, hautatu **Tests → Gehitu proba-kasua**. Jarri izenburua, idatzi ikaslearen mezua eta azaldu espero duzun portaera. Sakatu **Add**.
2. **Run** aukerak kasua konfiguratutako eredura bidaltzen du. **Run All** aukerak denak exekutatzen ditu eta erakundearen kuota erabil dezake. **Debug** aukerarekin LAMBek prestatutakoa ikus daiteke, ereduari erantzunik eskatu gabe.
3. Zabaldu emaitza **Test Runs** atalean, alderatu oharrarekin eta hautatu **Evaluate**. Jaso balorazioa eta arrazoia. Espero den portaera erreferentzia da berrikuspena egiteko.

{{< capture src="/en/guides/0.9/img/test-case.png" alt="«Missing price» proba, galderarekin eta espero den erantzunarekin." caption="Eskatu iturrian ageri ez den datu bat, asmatutako erantzunak errazago antzemateko." >}}

## Erantzuna okerra bada {#repeat}

Egiaztatu lehenengo iturria, gero berreskuratutako pasartea eta azkenik jarraibideak. Aldatu gauza bakarra eta errepikatu hiru probak. Eredua aldatzen bada ere, errepikatu probak. [Argitaratu aurretik](/eu/guides/0.9/publishing/), erabaki zer akatsek eragotziko luketen laguntzailea eskolan erabiltzea.
