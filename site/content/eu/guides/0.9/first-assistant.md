---
title: "Sortu lehen laguntzailea"
description: "Eman zeregin bakarra laguntzaileari. Egiaztatu zer egiten duen ikasleak datu garrantzitsu bat eman gabe uzten duenean."
translationKey: v09-first-assistant
weight: 20
needs: "[Ireki Creator](/eu/guides/0.9/start-here/) irakasten duzun erakundean. Oraindik ez duzu ikastaroko fitxategirik behar."
result: "`Field_coach` berriro ireki eta ordua galdetzea lor dezakezu. Badakizu zer jarraibide aldatu epea asmatzen badu."
---

## Eskatu falta den datua galdetzeko {#create}

**Laguntzailea** helburu jakin baterako prestatzen duzun txata da. Ikasle batek ura bildu du laborategirako. Entregatzeko ordua kalkulatu aurretik, zer galdetu beharko lioke laguntzaileak?

1. **Ikaskuntza Laguntzaileak** atalean, sakatu **Sortu Laguntzailea**. Idatzi `Field_coach` izena eta «Planifikatu lagin baten bilketa.» deskribapena.
2. **Sistemaren Prompt-a** eremuan laguntzaileak jarraituko dituen jarraibideak daude. Ordeztu adibidea testu honekin.

> Lagundu ur lagina noiz entregatu planifikatzen. Galdetu zer ordutan bildu dudan. Eperik ematen ez badizut, eskatu laborategiko araua. Ez asmatu.

## Erabili erakundeko eredua {#model}

**Ereduak** sortzen ditu erantzunak. Utzi **Eredu lehenetsia** hautatuta. **RAG Prozesatzailea** eremuan, hautatu **No Rag**. Horrela LAMBek ez ditu ikastaroko fitxategiak erabiliko lehen proba honetan.

**Prompt Txantiloia** eremuan, ordeztu adibide osoa `{user_input}` testuarekin, giltzak barne. Hor jartzen du LAMBek ikaslearen mezua. Horrela, adibideko jarraibideek ez dute elkarrizketan eraginik izango.

{{< capture src="/eu/guides/0.9/img/teacher-coach.png" alt="Field_coach, No Rag, eredu lehenetsia eta mezua bakarrik duen txantiloia." caption="Gorde aurretik, egiaztatu bi testu-eremuak." >}}

{{% details title="Geroago, beste eredu bat behar baduzu" closed="true" %}}

- **Eredu lehenetsia** aukerak erakundearen hautua erabiltzen du. Administratzaileak aldatzen badu, hurrengo erantzuna alda daiteke.
- **Eredu azkarra** aukerak erakundearen eredu azkarra erabiltzen du. Halakorik ez badago, LAMBek eredu lehenetsia erabiliko du eta zure hautua gordeko du.
- Hornitzailea eta eredua zehazteko, aktibatu **Modu Aurreratua → Eredu zehatza**. Erakundeak eredu hori desgaitzen badu, eskaerak eredu lehenetsira bidera daitezke. Irakurri abisua editatzean. Aldaketa gordez gero, eredu lehenetsia geratuko da hautatuta.

{{% /details %}}

## Proba ezazu {#try}

Sakatu **Gorde**. Ireki gordetako laguntzailea **Ikaskuntza Laguntzaileak** atalean eta hautatu **Txata**. Idatzi mezu hau ikaslea bazina bezala.

> Ur lagin bat daukat.

Ordua galdetu dizu? Saiatu «10:00etan» gehitzen. Laguntzaileak ez du oraindik laborategiko araua. Epea asmatzen badu, zehaztu jarraibidea, gorde eta hasi **txat berri bat** (**Chat History → New**). Aurreko elkarrizketak hasierako jarraibideak gordetzen ditu. Utzi laguntzaile hau argitaratu gabe.
