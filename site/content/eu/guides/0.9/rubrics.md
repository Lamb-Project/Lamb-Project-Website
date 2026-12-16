---
title: "Prestatu errubrika bat ebaluazio gainbegiraturako"
description: "Zehaztu bi irizpide, egiaztatu nota bat eskuz eta lotu errubrika PDFa berrikusiko duen laguntzaileari."
translationKey: v09-rubrics
weight: 350
needs: "Zeregin bat eta nota desberdinak merezi dituzten lanen adibideak."
result: "Adibideko nota eskuz kalkulatu eta irizpide bakoitzaren ekarpena azal dezakezu."
---

**LAMB 0.9ren aurrebista · Irakasleentzat.** Ariketa honetan ikasleek tokenizatzaile bat exekutatu eta hiru gauza entregatuko dituzte, komandoa, emaitza eta token kopuruaren azalpena. Emaitza bakarrik erakusten duen txostenak puntuen zati bat merezi du. Erabaki zenbat, laguntzailea konfiguratu aurretik.

## 1. Deskribatu zer ikusi nahi duzun {#create}

1. Creator-en, ireki **Ezagutza Iturriak → Errubrikak → Sortu errubrika**. Idatzi `Tokenizer_Lab` izenburua, deskribapen labur bat, irakasgaia eta hezkuntza-maila.
2. Hautatu **Puntuak** eta jarri **2** **Gehienezko Puntuazioa** eremuan. Hiru maila erabiliko ditugu irizpide bakoitzeko, 0tik 2ra. Jarduerak 10 punturen gainean erakutsiko du nota orokorra.
3. Idatzi lehen irizpidea, Ebidentziak, eta eman **60**ko pisua. Gehitu deskribapen bat. Maila bakoitzean, adierazi puntuak, etiketa eta entregan zer agertu behar den. Erabili **Gehitu Maila** edo kendu soberako errenkada gurutzea sakatuta, hiru maila izan arte.

{{< capture src="/eu/guides/0.9/img/rubric-create.png" alt="Ebidentzien irizpideak 60ko pisua eta 2, 1 eta 0 puntuko hiru maila editagarri ditu." caption="Beheko mailak zero puntu balio du. Deskribatu hori ere." details="#screenshots" >}}

4. Sakatu **Gehitu Irizpidea**, idatzi Azalpena eta eman **40**ko pisua. Erabili etiketa eta puntuazio berak. Egiaztatu pisuen batura **% 100** dela, gorde eta ireki berriro errubrika **Nire Errubrikak** atalean.

| Irizpidea | Osoa (2) | Partziala (1) | Falta da (0) |
|---|---|---|---|
| Ebidentziak · % 60 | Komandoa eta emaitza | Emaitza bakarrik | Emaitzarik ez |
| Azalpena · % 40 | Adibide batekin azaltzen du zergatik atera den kopuru hori | Kopurua deskribatzen du | Ez du azalpenik ematen |

{{< capture src="/eu/guides/0.9/img/rubric-example.png" alt="Gordetako taulan ebidentziek % 60ko pisua dute eta azalpenak % 40koa." caption="Irakurri errenkada bakoitza. Bi irakaslek bereiziko lituzkete elkarren ondoko mailak?" details="#screenshots" >}}

## 2. Egiaztatu nota eskuz {#score}

Ikasle batek `Output: 2` besterik ez duen PDFa entregatu du. Ebidentzietan **2 puntutik 1** lortu du eta azalpenean **2tik 0**. Hamar punturen gainean, `10 × (0,60 × 1/2 + 0,40 × 0/2) = 3`. Erantzun oso batek `tokenize "fish!"` komandoa eta `2` emaitza erakuts litzake, eta tokenizatzaile horrek harridura-marka aparteko token gisa zenbatzen duela azaldu.

Erabili **3/10** nota proposamena egiaztatzeko. Ereduak errubrika interpretatu eta nota bat proposatzen du. Zuri dagokizu ebidentziak eta kalkulua egiaztatzea.

## 3. Editatu edo gorde beste bertsio bat {#edit}

Ireki zure errubrika bat, sakatu **Editatu** eta egin klik gelaxka batean. Eremu laburretan sakatu Sartu, eta deskribapenetan Ctrl+Sartu (⌘+Sartu Mac-en). Esc teklak gelaxkako aldaketa bertan behera uzten du. Gorde aurretik **Desegin** eta **Berregin** erabil ditzakezu. Zuzendu markatutako eremuak eta hautatu **Eguneratu errubrika**. Jatorrizkoa beste ikastaro baterako gordetzeko, hautatu **Gorde errubrika berri gisa** eta jarri beste izenburu bat kopiari.

## 4. Hautatu errubrika laguntzailea sortzean {#select}

1. Sortu laguntzaile bat, adibidez `tokenizer_lab`. Hautatu zure erakundeak baimendutako eredu bat. Sortzerakoan, **Modu Aurreratua → RAG Prozesatzailea** atalean, hautatu **Rubric Rag** (`rubric_rag`). Lehendik dagoen laguntzailearen prozesatzailea blokeatuta badago, sortu beste laguntzaile bat.
2. **Hautatu Errubrika** atalean, bilatu `Tokenizer_Lab` eta markatu haren errenkada. Egiaztatu hautatutako izenburua. Erabili **Markdown** taula baterako edo JSON datu egituratuetarako. Utzi `{user_input}` txantiloi finkoa dagoen bezala.

{{< capture src="/eu/guides/0.9/img/rubric-selection.png" alt="Tokenizer_Lab hautatuta dago laguntzailean Markdown formatuarekin." caption="Bilaketak aukerak iragazten ditu. Markatu errenkadako botoia errubrika hautatzeko." details="#screenshots" >}}

3. Idatzi zeregina eta ebidentziarik ez dagoenerako araua sistemaren jarraibideetan. Adibidez, «Ebaluatu tokenizatzaile bati buruzko txostena. Komandoa, emaitza eta token kopuruaren azalpena jaso behar ditu. Emaitzarik ez badago, eman zero puntu ebidentzietan. Egin iruzkin bat irizpide bakoitzeko eta eman nota hamar punturen gainean».
4. Gorde, ireki berriro laguntzailea eta egiaztatu errubrika. Probatu aurreko erantzun laburrarekin, erantzun oso batekin eta gaiarekin zerikusirik ez duen beste batekin. Berrikusi azalpena eta nota kasu bakoitzean.
5. [Argitaratu laguntzailea](/eu/guides/0.9/publishing/). Beste irakasle batek konfiguratuko badu ikastaroa, partekatu laguntzailea harekin erakundearen arauen arabera. Egiaztatu jardueratik hauta dezakeela.

Jarraitu [Ebaluazio gainbegiratua](/eu/guides/0.9/supervised-assessment/) gidarekin adibideko PDFa entregatzeko, proposamena berrikusteko eta nota bat Moodlera bidaltzeko.

## Pantaila-argazkiei buruz {#screenshots}

Pantaila-argazkiak 2026ko abenduaren 16an egin ziren, berezko txata duen LAMB 0.9ren aurrebistarekin ([`d6c85bdf`](https://github.com/Lamb-Project/lamb/commit/d6c85bdf54a0f55811dae7ba26eebc3315758cd5)). Ariketako materiala asmatua da eta ingelesez utzi da irudietan. Erakustaldiko eredua tokiko simulagailu bat da.
