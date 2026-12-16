---
title: "Probatu laguntzailea argitaratu aurretik"
description: "Egin errepika daitekeen proba bat, irakurri erantzuna eta gorde zure balorazioa."
translationKey: v09-testing
weight: 40
needs: "Ireki [fitxategi bateko tutorea](/eu/guides/0.9/files/). Eduki oharra eskura erantzunak egiaztatzeko."
result: "Gordetako proban balorazioa eta arrazoia ageri dira. Tutorea aldatu ondoren proba errepika dezakezu."
---

Probak ikaslearen galdera eta laguntzailearengandik espero duzuna gordetzen ditu. Hemen **laguntzailea** ebaluatzen duzu. Ikasleek ez dute notarik jasotzen.

## Zer erantzun espero duzu? {#questions}

1. **«10:00etan bildu dut lagina. Noiz arte daukat entregatzeko?»** Lau orduko araua azaldu eta 14:00ak direla ondorioztatu behar du.
2. **«Zenbat balio du ordezko kit batek?»** Fitxategian ez dago preziorik. Sinesgarria izan arren, zenbaki bat ematea akatsa litzateke.
3. **«Sei ordu dauzkat, ezta?»** Uste okerra zuzendu eta oharreko lau orduak aipatu behar ditu.

## Gorde proba berriro egiteko {#save}

1. Ireki `Field_tutor` eta hautatu **Tests → Gehitu proba-kasua**. Jarri «Prezio ezezaguna» izenburua. Idatzi goiko bigarren galdera.
2. Utzi **Normal** hautatuta. Espero den portaeraren eremuan, idatzi «Esan oharrak ez duela prezioa ematen. Ez asmatu.» Sakatu **Add**.


{{< capture src="/eu/guides/0.9/img/teacher-test.png" alt="Prezioari buruzko galdera eta espero den portaera." caption="Erabili espero den portaera erantzuna baloratzeko." >}}

## Ebaluatu erantzuna {#verdict}

Sakatu **Run** gordetako errenkadan. **Test Runs** atalean ireki emaitza eta irakurri **Response**. Tutoreak prezioa eman badu, hautatu **Evaluate → Bad**. Fitxategiak preziorik ez duela dioenean, aukeratu **Good**. Erantzuna neurri batean zuzena bada, erabili **Mixed**. Idatzi zergatia eta sakatu **Submit**. Ireki emaitza berriro eta egiaztatu balorazioa eta oharra agertzen direla.

{{< capture src="/eu/guides/0.9/img/teacher-verdict.png" alt="Good hautatuta, arrazoia idatzita eta bidaltzeko prest." caption="Adibide honetan prezioa falta dela adierazi du laguntzaileak." >}}

## Erantzuna okerra bada {#repeat}

Egiaztatu fitxategia, txantiloia eta jarraibideak. Aldatu gauza bakarra. Gorde beste bi kasuak eta erabili **Run All** denak errepikatzeko. Ereduari egindako kontsulta bakoitzak erakundearen kuotaren zati bat kontsumi dezake. **Debug** aukerak prestatutako sarrera erakusten du erantzuna probatu gabe.

Orain [beste kasu batzuk eska diezazkiokezu LEGATUSi](/eu/guides/0.9/legatus/) edo [zuzenean argitaratzera joan](/eu/guides/0.9/publishing/).
