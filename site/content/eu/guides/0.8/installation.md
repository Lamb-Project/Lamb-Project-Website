---
title: Prestatu LAMB 0.8 instalazio bat
description: Hautatu berrikuspen bat, jarraitu hedapen-jarraibideak eta egiaztatu zerbitzua irakaskuntzako pilotu-proba baten aurretik.
translationKey: v08-installation
weight: 8
aliases: [/guides/installation/]
---

**Sistema-administratzaileentzat.** Hasi proba-ingurune isolatu batean. Jarraibide hauek 0.8 bertsiorako dira. Txat integraturako, jarraitu [0.9 instalatzeko eta eguneratzeko gida](/eu/guides/0.9/installation/).

## 1. Hautatu exekutatuko duzun bertsioa {#1-select-the-version-you-will-run}

Erabili [LAMB 0.8 iturburu-lerroa](https://github.com/Lamb-Project/lamb/tree/v0.8). Erregistratu hedatzen duzun berrikuspen zehatza eta erabili bere dokumentazioa. Ez nahastu beste adar bateko jarraibideak hautatutako edukiontziekin.

Erreferentzia hauek `v0.8` (`ab4dafa4`) bertsiora daramate.

- [Docker bidezko instalazio-jarraibideak](https://github.com/Lamb-Project/lamb/blob/ab4dafa4f6c6b51b5158f9f79ff1afce97ac419f/Documentation/installation/deployLocal.md).
- [Ekoizpeneko hedapena Hetzner Cloud-en](https://github.com/Lamb-Project/lamb/blob/ab4dafa4f6c6b51b5158f9f79ff1afce97ac419f/Documentation/installation/deployNext.md).
- [Biltegiaren README fitxategia](https://github.com/Lamb-Project/lamb/blob/ab4dafa4f6c6b51b5158f9f79ff1afce97ac419f/README.md).

Dokumentu batzuek **LAMB NEXT** izena erabiltzen dute hedapen honetarako. Jarraitu hautatutako etiketako fitxategiak.

## 2. Prestatu ingurunea {#2-prepare-the-environment}

Prestatu Git, Docker eta Docker Compose v2 dokumentatutako edukiontzi-biderako. Aukeratu instalazio-direktorioa eta atakak, sorkuntza- eta embedding-hornitzaileak, zerbitzuen helbideak eta hasierako administrazio-ezarpenak. Gorde kredentzialak biltegi publikoetatik eta pantaila-argazkietatik kanpo.

Tokiko Docker konfigurazio batek eta ekoizpen-zerbitzu batek eskakizun desberdinak dituzte. Ikasleek erabiliko duten hedapen batek instituzio-helbide bat, HTTPS, sarbide-politika bat, babeskopiak eta operadore izendatu bat behar ditu. [Planifikatu erantzukizun horiek](/eu/institutions/operations/) ikastaro bat gonbidatu aurretik.

## 3. Jarraitu hautatutako hedapen-gida {#3-follow-the-selected-deployment-guide}

Erabili berrikuspen horren ingurune-txantiloia eta hedapen-jarraibideak. Ezarri esplizituki aurreikusitako eredu- eta embedding-zerbitzuak. Web-orri batek funtzionatzeak ez du frogatzen ereduetarako sarbidea, berreskurapena edo LMSarekiko konexioa prest daudenik.

Lehendik dagoen instalazio baterako, egin datu iraunkorren babeskopia eta entseatu bertsio-berritzea beste kopia batean. Egiaztatu leheneratze bat, irakasleek edo ikasleek erabiltzen duten zerbitzua aldatu aurretik.

**Hurrengo urratsa** · [Konfiguratu lehen erakundea](/eu/guides/0.8/first-administration/) (0.8) · [0.9](/eu/guides/0.9/first-administration/). Zerbitzuak martxan daudenean, izendatu ikastetxeko administratzailea eta probatu irakasle baten kontua.

## 4. Egiaztatu irakaskuntza-lan-fluxu txiki bat {#4-verify-a-small-teaching-workflow}

1. Hasi saioa aurreikusitako sortzaile-kontuarekin eta erakundearekin.
2. Sortu laguntzaile bat eta lortu erantzun bat konfiguratutako eredutik.
3. Gehitu ikastaroko dokumentu sintetiko bat eta egiaztatu pasarte ezagun bat berreskuratzen dela.
4. Argitaratu laguntzailea eta probatu aukeratutako [LTI sarbide-bidea](/eu/guides/0.8/lti/) irakasle-kontuekin eta erakustaldiko ikasle-kontuekin.
5. Egiaztatu jardueraren kontrol egokiak, elkarrizketa-politika eta kalifikazioen itzulera, halakorik badago.
6. Berretsi nork kudeatuko dituen eguneraketak, sarbide-eskaerak eta gorabeherak.

**Espero den emaitza:** berrikuspen ezagun batean dokumentatutako pilotu-proba errepikagarri bat, irakaskuntza-lan-fluxua egiaztatuta eta operadore bat esleituta.

## Konfigurazioaz hitz egin nahi duzu? {#want-to-discuss-the-setup}

LAMB taldeak [prestakuntza](/eu/contact/#training) eta [aholkularitza](/eu/contact/#consultancy) eskaintzen ditu; aholkularitza erakustaldi batekin has daiteke. Idatzi contact-lamb-project@proton.me helbidera eta esan zein ingurune eta irakaskuntza-lan-fluxu ari zaren aztertzen.
