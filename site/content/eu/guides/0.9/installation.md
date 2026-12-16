---
title: "Instalatu 0.9 edo probatu eguneratzea"
description: "Exekutatu berezko txata duen bertsioa instalazio garbi batean edo egiaztatu migrazioa leheneratutako kopian zerbitzua aldatu aurretik."
translationKey: v09-installation
weight: 160
needs: "Kudeatzen duzun zerbitzari bat eta aparteko proba-ingurunea. LAMB martxan badago, hasi egiaztatutako babeskopia batekin."
result: "Egiaztapen-scriptak espero zenuen bertsioa erakusten du. Saioa hasteko orria ireki eta behar izanez gero jatorrizko zerbitzua berreskura dezakezu."
---

Gida hau [0.9 bertsio hautagaiaren `d6c85bdf` berrikuspenari](https://github.com/Lamb-Project/lamb/tree/d6c85bdf54a0f55811dae7ba26eebc3315758cd5) dagokio. Creatorrek, ikasleen txatak eta gainbegiratutako ebaluazioak helbide publiko bera dute. Ez da aparteko Open WebUI zerbitzurik behar. **LAMB badarabilzu, [probatu eguneratzea](#upgrade) lehenik.**

Hiru interfaze egiaztatu behar dira. Irakasleek **Creator** eremuan prestatzen dituzte laguntzaileak. Ikasleek ikastarotik irekitzen dute **txata** edo ebaluazioa. Ezagutza-baseak (KB) pasarteak bilatzen ditu laguntzaileentzat. Liburutegiak materialak gordetzen ditu.

## Tokiko instalazio berria {#fresh}

Erabili Python 3.9 edo berriagoa, Git, Bash eta Docker Compose V2. Direktorio huts batean eta Compose proiektu berri batekin, exekutatu agindu hauek. Hautatu baimendutako hornitzailea edo utzi gerorako. Konfigurazioak `.env` sortzen du erroan. Babestu eta gorde babeskopia.

```sh
git clone https://github.com/Lamb-Project/lamb.git lamb-09-pilot
cd lamb-09-pilot
git checkout --detach d6c85bdf54a0f55811dae7ba26eebc3315758cd5
bash scripts/setup.sh
bash scripts/deploy-native.sh --expected-revision "$(git rev-parse HEAD)"
bash scripts/verify-deployment.sh --expected-revision "$(git rev-parse HEAD)"
```

Ireki konfiguratutako helbidea (lehenetsia `http://localhost:9099`). Egiaztatu berrikuspena, hiru web-aplikazioak eta ezagutza-basearen eta liburutegiaren zerbitzuak. Eskolarako, jarraitu [HTTPS eta proxy jarraibideei](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/installation/native-09.md#https), plataformak eta erabiltzaileek atzi dezaketen ostalari-izenarekin. Egiaztapenean erabili proiektu, ingurune eta konfigurazio-fitxategi berak.

## Probatu eguneratzea {#upgrade}

1. Irakurri [kopia, bihurketa eta leheneratze prozedura](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/native-student-chat-upgrade.md). Jaso berrikuspena, konfigurazioa, bolumenak, erregistroak eta kopuruak. Gelditu idazketak bi biltegien eta igotako fitxategien kopia koherentea egiteko. Gorde aurreko zerbitzua eta gakoak leheneratzeko.
2. Egiaztatu eta leheneratu kopia ingurune isolatu batean. Mantendu administratzailearen helbidea eta konfiguratu `LAMB_ADMIN_EMAIL`, `LAMB_ADMIN_NAME` eta `LAMB_ADMIN_PASSWORD`. Abiarazi bertsio berria kopian, egiaztatu eta gelditu idazketa inportatu aurretik. Exekutatu lehenik txat-bihurgailuaren aurrebista. Berrikusi ebazteke dagoen erregistro eta lotura bakoitza.
3. Alderatu transkripzioak, eranskinak, baimenak, entregak eta kalifikazioak. Probatu lehengo estekak aurretik erabili dituzten irakasle eta ikasleekin. Saiatu kopia leheneratzen. Errepikatu egiaztapenak behin betiko aldaketan, eta atzera egiten baduzu, gorde ondorengo aldaketak bereizita.

[Konfiguratu lehen erakundea](/eu/guides/0.9/first-administration/) · [Aukeratu plataformako esteka](/eu/guides/0.9/lti/) · [0.8 gida](/eu/guides/0.8/installation/)
