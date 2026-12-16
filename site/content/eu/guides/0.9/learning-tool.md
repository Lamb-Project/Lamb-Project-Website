---
title: "Konektatu ikaskuntza-tresna laguntzaile bati"
description: "Mugatu Creator APIaren gakoa nahi dituzun laguntzaileetara, probatu konexioa eta egiaztatu plataformatik abiarazten dela."
translationKey: v09-learning-tool
weight: 210
needs: "Zerbitzaria duen aplikazioa, proba-LAMBen helbidea eta argitaratutako laguntzaile bat erabiltzeko baimena eman dezakeen jabea."
result: "Zerbitzariak adostutako laguntzailea bakarrik ikusten du eta haren identifikatzaile zehatza erabilita jasotzen du erantzuna."
---

Irakasleek **Creator** izeneko lan-eremuan prestatzen dituzte laguntzaileak. Zure aplikazioak laguntzaile horietako bati egingo dio dei, haren jarraibideekin eta iturriekin. Baliabideak terminaletik kudeatzeko, jo [Creatorren komando-lerrora](/eu/guides/0.9/cli/).

## 1. Aukeratu aplikazioaren sarbidea {#key}

Eskatu erakundeari APIrako sarbidea gaitzeko. Adostu argitaratutako proba-laguntzaile bat eta egiaztatu haren zenbakizko identifikatzailea jabearekin. Baimendutako Creator kontuarekin, ireki API gakoen orria. Gehitu etiketa eta iraungitze-data, hautatu **laguntzaile hori bakarrik** eta egiaztatu hautapena. Zerrenda hutsik uzten baduzu, kontuak une horretan erabil ditzakeen argitaratutako laguntzaile guztiak har ditzake.

Kopiatu gakoa agertzen denean aplikazioaren zerbitzariko sekretu-biltegian. Ez jarri nabigatzailean edo ikastaroaren ezarpenetan.

## 2. Egiaztatu eskaera bat {#verify}

Bidali `Authorization: Bearer <key>` zure zerbitzaritik egiaztatutako LAMB helbidera bi eskaeretan. Hasi `GET /v1/models` eskaerarekin. Egiaztatu `data` zerrendan adostutako identifikatzailea bakarrik agertzen dela, adibidez `lamb_assistant.42`. Beste laguntzaile bat agertzen bada, gelditu eta berrikusi gakoaren baimenak. Zerrenda hutsik badago, begiratu argitalpena eta egungo baimenak.

Ordeztu adibideko identifikatzailea jasotako balioarekin. Bidali JSON hau `POST /v1/chat/completions` helbidera eta egiaztatu erantzuna `choices[0].message.content` eremuan.

```json
{
  "model": "lamb_assistant.42",
  "stream": false,
  "messages": [
    {
      "role": "user",
      "content": "10:00etan bildu dut lagina. Noiz arte daukat entregatzeko?"
    }
  ]
}
```

## 3. Aukeran · Probatu ikastaroarekiko integrazioa {#tool}

[Aplikazio-txantiloiak](https://github.com/Lamb-Project/lamb-tool-template/tree/4ad73dc9e278c9a1da2d7f2095c92d96915a2614) LTI 1.1 ezarpen propioak ditu. Erregistratu aplikazioaren abiarazte-URLa eta kredentzialak proba-ikastaro batean. Egiaztatu irakaslearen hautaketa, ikaslearen erantzuna, gordetako lana eta kalifikazio-eskala berriro kargatu ondoren. Egiaztatu nota plataforman. Amaitzean, baliogabetu probako gakoa.

[0.8 bertsioarekin egindako adibide irudiduna](/eu/guides/0.8/learning-tool/) · [Garatzaileentzako baliabideak](/eu/developers/)
