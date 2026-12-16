---
title: "Prestatu PDFak eta hobetu bilaketa"
description: "Aukeratu iturria nola zatitu, egiaztatu irudi bat eta zuzendu testuingurua galdu duen pasartea."
translationKey: v09-managing-knowledge
weight: 240
needs: "Edita dezakezun [ezagutza-basea](/eu/guides/0.9/knowledge/) eta jatorrizko iturria alderatzeko."
result: "Erantzunaren jatorrian dagoen pasarteak jatorrizko baldintzak edo salbuespenak gordetzen dituen egiazta dezakezu."
---

## Aukeratu prozesadorea {#sources}

[Edukia sartzean](/eu/guides/0.9/knowledge/#ingest), erabili `simple_ingest` testu arrunterako. Bideo bat inportatzeak huts egiten badu, eskuratu erabiltzeko baimena duen transkripzioa, egiaztatu hizlarien izenak eta igo testua.

PDFetarako, probatu `markitdown_plus_ingest` erabilgarri badago. Aurrebista honetan aukeratu `standard` eta doitu luzera eta gainjartzea. Egiaztatu dokumentuaren hasierako, erdiko eta amaierako galderak.

**Muga ezagunak.** [Orrialdekako moduan](https://github.com/Lamb-Project/lamb/issues/654) erreferentziak orrialde batez desbidera daitezke. [Atalkako moduan](https://github.com/Lamb-Project/lamb/issues/655) testua eta irudiak gal daitezke. PDFa dagoeneko inportatu baduzu, alderatu lagin bat aipamenak erabili aurretik.

## Egiaztatu irudiak eta taulak {#images}

1. Hautatu `basic` `image_descriptions` aukeran irudiak lokalean erauzteko eta fitxategi-izenarekin etiketatzeko. Bertsio honetan `llm` aukerak irudiak OpenAIra bidaltzen ditu. Egiaztatu baimena aurretik.
2. [Bilatu irudi-oin bat](/eu/guides/0.9/knowledge/#query). Egiaztatu ikaslearen kontutik estekak irudia irekitzen duela. Alderatu taulako balio bat PDFko zutabearen izenburuarekin eta unitatearekin. Bananduta geratu badira, igo zuzendutako testu-zatia.

## Zuzendu iturria {#update}

**Fitxategiak** atalean, jabeak **Editatu aipamena** erabil dezake iturria pasarte guztietan adierazteko. **Sortu pasarteak berriro** agertzen bada eta lau orduko arauak subjektua galdu badu, handitu zatiaren tamaina edo gainjartzea. Gainjartzeak tamaina baino txikiagoa izan behar du. Sortu berriro, errepikatu kontsulta eta egiaztatu araua eta «ur-laginak» batera agertzen direla.
