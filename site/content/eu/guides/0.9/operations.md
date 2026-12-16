---
title: "Aztertu hutsegiteak, kontsumoa eta eguneraketak"
description: "Aurkitu huts egindako erantzun baten jatorria, interpretatu ikastaroko kuota eta probatu bertsio-aldaketa."
translationKey: v09-operations
weight: 200
needs: "Martxan dagoen zerbitzua, dagokion erakundea eta proba-eskaeraren tokiko ordua."
result: "Eskaera zein zerbitzutara iritsi den ikus dezakezu eta aldaketa baten ostean errepikatu, ikastaroko datuak txostenean azaldu gabe."
---

## Aurkitu huts egin duen zerbitzua {#log}

Erakundearen panelean, zabaldu **Zerbitzuen erregistroa**. Bilatu gertakariaren ordua, ordu-eremuak kontuan hartuta. Erregistroak ordu bereko antzeko hutsegiteak biltzen ditu eta 30 eguneko gertakariak zenbatzen ditu. Freskatzeak historia irakurtzen du. Zerbitzua berreskuratu dela egiaztatzeko, errepikatu kalterik gabeko proba bat.

{{< capture src="/eu/guides/0.9/img/service-log.png" alt="Zerbitzuen erregistroa, ereduaren bi hutsegite sarrera bakarrean bilduta." caption="Egiaztatu gertakari kopurua ere, errenkada kopuruaz gain." >}}

- **Berreskuratzea**. Kontsultatu bilduma zuzenean. Pasartea itzultzen badu, berrikusi laguntzailearen basea eta berreskuratze-prozesadorea.
- **Eredua**. Egiaztatu erabilgarritasuna, kredentzialak eta eskaera-mugak. Guneko administratzaileak erakundeak aldera ditzake **Admin** atalean. [Erregistroaren erreferentzia](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/organization-service-log.md).

## Interpretatu ereduetarako sarbidearen txostena {#usage}

**Settings → LLM access** atalean, sakatu **Refresh usage**. Alderatu esleitutako kuotak eta erabilitako tokenak. Zabaldu ikastaroa eta jarduera eta deskargatu CSV fitxategia ereduka. Baliteke zain dauden tokenen xehetasunak falta izatea. Kostua falta bada, ezezaguna da, token kopurua ageri bada ere. Estimazioek uneko tarifak erabiltzen dituzte eta ez dituzte deskontuak edo bestelako karguak jasotzen.

## Egiaztatu eguneraketa kopia batean {#upgrade}

[Leheneratu kopia ingurune isolatu batean](/eu/guides/0.9/installation/#upgrade). Desgaitu benetako zerbitzuetarako bidalketak. Alderatu irakasle bat, ikasle bat, aurreko jarduera bat, elkarrizketa bat, eranskin bat eta ebaluazio bat bi bertsioetan. Konpondu erregistro edo baimen faltak eta egiaztatu aurreko bertsioa leheneratu dezakezula aldaketa programatu aurretik.
