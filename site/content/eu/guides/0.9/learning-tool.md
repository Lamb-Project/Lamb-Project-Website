---
title: "Konektatu ikaskuntza-tresna laguntzaile bati"
description: "Mugatu Creator APIaren gakoa nahi dituzun laguntzaileetara, probatu konexioa eta egiaztatu plataformatik abiarazten dela."
translationKey: v09-learning-tool
weight: 310
---

Ikastaroko txat arrunt baterako, [argitaratu laguntzailea](/eu/guides/0.9/publishing/) eta konfiguratu jarduera. Jarraitu gida honi interfaze propioa duen aplikazio bat sortzeko, adibidez tutore bat eta ondoren hausnarketa-inprimaki bat.

## 1. Aukeratu aplikazioaren sarbidea {#key}

Eskatu erakundeko administratzaileari Creator APIrako sarbidea gaitzeko. Argitaratu probako laguntzailea eta ireki API gakoen orria. Sortu etiketa argia eta iraungitze-data dituen gakoa. Hautatu tresnak behar duen laguntzailea soilik. Aukeraketa hutsik utziz gero, **une horretan erabil ditzakezun argitaratutako laguntzaile guztiak** sar daitezke. Egiaztatu zerrenda berretsi aurretik.

Kopiatu gakoa agertzen denean eta gorde aplikazio-zerbitzariaren sekretu-biltegian. Ez sartu nabigatzailean edo plataformaren konfigurazioan. Ikaslearen [ereduetarako sarbide-gakoak](/eu/guides/0.9/llm-access/) beste helburu bat du.

## 2. Egiaztatu eskaera bat {#verify}

Zerbitzaritik, erabili gakoa Bearer token gisa. Egin `GET /v1/models` eskaera eta egiaztatu zerrenda. Erabili laguntzailearen `id` zehatza `model` eremuan `POST /v1/chat/completions` eskaeran. Bidali datu pribaturik gabeko galdera bat. Zerrenda hutsik badago, berrikusi argitalpena, gakoaren hautaketa eta irakaslearen uneko baimenak.

## 3. Probatu tresna bereizia {#tool}

[Aplikazio-txantiloiak](https://github.com/Lamb-Project/lamb-tool-template/tree/4ad73dc9e278c9a1da2d7f2095c92d96915a2614) LTI 1.1 ezarpen propioak ditu. Erregistratu aplikazioaren abiarazte-URLa eta kredentzialak proba-ikastaro batean. Egiaztatu irakaslearen hautaketa, ikaslearen erantzuna, gordetako lana eta kalifikazio-eskala berriro kargatu ondoren. Egiaztatu nota plataforman. Amaitzean, baliogabetu probako gakoa.

[0.8 bertsioarekin egindako adibide irudiduna](/eu/guides/0.8/learning-tool/) · [Garatzaileentzako baliabideak](/eu/developers/)
