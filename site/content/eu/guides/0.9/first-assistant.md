---
title: "Sortu zure lehen ikaskuntza-laguntzailea"
description: "Prestatu landa-lanerako tutore bat, aukeratu nork kudeatuko duen eredua eta probatu ikasleek erabili aurretik."
translationKey: v09-first-assistant
weight: 10
---

Ikasle batek 10:00etan hartu du ur-lagina. Zer ordutarako iritsi behar du laborategira? Sortu ikasleari erantzuna apunteetan oinarrituta aurkitzen lagunduko dion laguntzailea.

**Inprimakia ireki aurretik**, [prestatu oharra eta ezagutza-basea](/eu/guides/0.9/knowledge/). Lehen aldiz gordetzean finkatuko da berreskuratze-metodoa.

## 1. Zehaztu tutorearen zeregina {#create}

1. Sartu Creator aplikazioan erakundetik edo [ikastarotik](/eu/guides/0.9/creator-codes/). Egiaztatu erakundea eta ea [talde batean](/eu/guides/0.9/teams/) ari zaren.
2. **Ikaskuntza Laguntzaileak → Sortu Laguntzailea** atalean, eman `Field_tutor` izena. Idatzi deskribapen bat ikasleentzat, adibidez «Antolatu irteera eta egiaztatu laginak entregatzeko epea».
3. Idatzi jarraibideak **Sistemaren Prompt-a** eremuan. Probatu testu hau.

> Lagundu ikasleei irteera antolatzen. Galdetu zer ordutan hartu duten lagina. Erabili ikastaroko apunteak. Arau bat falta bada, esan.

4. **RAG Prozesatzailea** eremuan, hautatu **Simple Rag**. Markatu `field_course`. Mantendu `{context}` eta `{user_input}` txantiloian.

{{< capture src="/eu/guides/0.9/img/assistant-field.png" alt="Field_tutor deskribapenarekin, jarraibideekin eta eredu lehenetsiarekin." caption="Simple Rag hautatuta dago eta field_course laukia markatuta dago." >}}

## 2. Aukeratu eredua {#model}

- **Eredu lehenetsia** aukerak erakundearen hautua erabiltzen du. Administratzaileak aldatzen badu, hurrengo erantzuna alda daiteke.
- **Eredu azkarra** aukerak erakundearen eredu azkarra erabiltzen du. Halakorik ez badago, LAMBek eredu lehenetsia erabiliko du eta zure hautua gordeko du.
- Hornitzailea eta eredua zehazteko, aktibatu **Modu Aurreratua → Eredu zehatza**. Erakundeak eredu hori desgaitzen badu, eskaerak eredu lehenetsira bidera daitezke. Irakurri abisua editatzean. Aldaketa gordez gero, eredu lehenetsia geratuko da hautatuta.

## 3. Egin lehen galdera {#try}

Gorde laguntzailea. Ireki haren txata eta idatzi «Lagin bat daukat». Noiz hartu duzun galdetu beharko lizuke. Horrela probatzen da tutorea. **LAMB LEGATUS** panelak sortze-lanetan laguntzen dizu.

[Probatu hiru galdera](/eu/guides/0.9/testing/). Jarraibideak aldatzean, hasi elkarrizketa berri bat. Elkarrizketa bakoitzak hasierako sistemaren mezua gordetzen du.
