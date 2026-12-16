---
title: "Konfiguratu lehen erakundea"
description: "Sartu guneko administrazioan, aukeratu ikastetxeko arduraduna, konektatu eredu bat eta probatu ikastaro bat bi konturekin."
translationKey: v09-first-administration
weight: 160
---

**LAMB 0.9ren aurrebista · Guneko eta ikastetxeko administratzaileentzat.** Instalazioa amaitutakoan, jarraitu Campus Nordeko adibideari probako ikastaro batean. [0.8 erabiltzen baduzu, ikusi haren gida](/eu/guides/0.8/first-administration/).

## 1. Sartu guneko administratzailearen kontuarekin {#sign-in}

Ireki LAMBen helbide publikoa. Creator-en sartzeko, erabili lehen aldiz abiaraztean `LAMB_ADMIN_EMAIL` eta `LAMB_ADMIN_PASSWORD` aldagaiei emandako helbide elektronikoa eta pasahitza. **Administrazioa** ikusten ez baduzu, egiaztatu zer konturekin sartu zaren inori alta eman aurretik.

Sistemaren erakundea sortuta dago dagoeneko. Erakunde bateko kideek ereduen konfigurazioa eta administrazioa partekatzen dituzte. Arau berak dituzten irakasle gutxi batzuekin probatzeko, sistemaren erakundea eta irakasleen ohiko kontuak erabil ditzakezu. Campus Nordek administratzaile, sarbide-arau edo ereduetarako aurrekontu propioa behar badu, sortu erakunde bat ikastetxearentzat. Erakunde berean hainbat ikastaro egon daitezke.

## 2. Izendatu ikastetxeko administratzailea {#school}

1. Joan **Administrazioa → Erabiltzaile Kudeaketa → Sortu Erabiltzailea** atalera. Sortu Creator-eko kontu arrunt bat sistemaren erakundean ikastetxea kudeatuko duen pertsonarentzat. Adibidean, Marta da. Dagoeneko kontua badu, saltatu urrats hau.
2. Joan **Administrazioa → Erakundeak → Sortu Erakundea** atalera. Idatzi Campus Nord eta identifikatzaile bakarra, adibidez `science-eu`. Erabili letra xeheak, zenbakiak eta marratxoak.
3. Hautatu Marta. Gordetzean, haren kontua Campus Nordera **lekualdatuko da**, eta hango administratzailea izango da. Guneko administratzaileek sistemaren erakundean jarraitu behar dute. Eremua hutsik utziz gero, geroago aukeratu ahal izango duzu administratzailea ikastetxeko kideen zerrendan.
4. Utzi izen-ematea desgaituta proban. Kopiatu sistemaren konfigurazioa soilik ikastetxeak hornitzaile horiek **eta haien kredentzialak** erabiltzeko baimena badu. Kopia behin egiten da. Gorde, itxi saioa eta sartu Martaren kontuarekin.

{{< capture src="/eu/guides/0.9/img/first-school.png" alt="Campus Nordeko inprimakia, Marta hautatuta, izen-ematea desgaituta eta kopia gaituta." caption="Erabili beste kontu bat ikastetxea kudeatzeko." details="#screenshots" >}}

## 3. Egiaztatu eredu bat {#model}

Joan **Erakunde Admin → Settings → API** atalera. Egiaztatu baimendutako hornitzailea, zerbitzariaren helbidea eta kredentzialak. Ikastetxeak konexiorik ez badu, konfiguratu guneko administratzailearekin. Egiaztatu konexioa eta gaitu gutxienez eredu bat **Manage Models** aukerarekin. Zerrenda hutsik badago, egiaztatu LAMB hornitzailearekin konekta daitekeela eta ereduen zerrenda irakur dezakeela.

**Eredu orokor lehenetsia** atalean, hautatu hornitzailea eta ondoren gaitutako ereduetako bat. Sakatu **Commit Changes** eta ireki berriro orria hautatutakoa egiaztatzeko. Erakundeak eredu hori erabiliko du besterik eskatzen ez denean.

{{< capture src="/eu/guides/0.9/img/first-model.png" alt="Hornitzailearen eta ereduaren eremuetan openai eta gpt-4o ageri dira." caption="Tokiko simulagailu baten balioak dira. Hautatu bidaliko diren materialak jasotzeko baimena duen hornitzailea." details="#screenshots" >}}

Probatu [eredu lehenetsia eta azkarra](/eu/guides/0.9/first-assistant/#model). Eredu jakin bat desgaituz gero, laguntzaileak erakundeko eredu lehenetsia erabil dezake. Egiaztatu material bera prozesatzeko baimena duela, bidalitako PDFak barne. Berrikusi [LEGATUSen eta itzulpenen ereduak](/eu/guides/0.9/legatus/#data) bereizita, Moodlerako sarbidea gaitu aurretik.

## 4. Konektatu jardueren tresna {#activity}

**LTI 1.1** erabiltzeko, sartu berriro guneko administratzailearen kontuarekin. **Administrazioa → LTI konfigurazioa** atalean, ezarri eta gorde kontsumitzailearen gakoa eta partekatutako sekretua.

Helarazi abiarazteko URLa, gakoa eta jatorrizko sekretua campus birtualeko administratzaileari kanal seguru baten bidez. Sartu balio berak campuseko kanpoko tresnan. Pantailako izartxoek ez dute sekretu gisa balio.

{{< capture src="/eu/guides/0.9/img/first-activity-tool.png" alt="Abiarazteko URLa, adibideko gakoa eta ezkutatutako sekretua." caption="Erabili gunearen HTTPS helbide publikoa eta gehitu /lamb/v1/lti/launch amaieran. Irudiko helbidea eta gakoa tokiko proba batekoak dira." details="#screenshots" >}}

Ikusi [Moodleko eremuak](/eu/guides/0.9/moodle/). Ikastaroko tresnak, ikastetxeko Creator estekak eta banaka argitaratutako laguntzaileek sarbide-datu desberdinak dituzte.

**LTI 1.3** erabiltzeko, jarraitu [campusa erregistratzeko urratsei](/eu/releases/0.9/#lti-13). Aurreko gakoa eta sekretua 1.1 bertsiorako soilik dira.

## 5. Eman sarbidea irakasleei {#teachers}

- **Pasahitza.** Sortu kontua Campus Norden edo gaitu erakunde horretan izena emateko aukera eta eman irakasleari izena emateko gakoa pribatuan. Erabili 8 eta 64 karaktere artean, azenturik gabeko letra latinoak, zenbakiak, marratxoak eta azpimarrak. Lehen eta azken karaktereek letrak edo zenbakiak izan behar dute.
- **Ikastarotik.** Eman irakasleari Campus Nordeko [sortzaile-kodea](/eu/guides/0.9/creator-codes/). Jarduerak eskatzen dionean sartuko du. Izena emateko gakoa beste bat da.
- **Creator-erako esteka propioa.** Ikastetxeko ezarpenetan, konfiguratu LTI Creator bere gako eta sekretuarekin. Erregistratu beste kanpoko tresna bat irakasleentzat, ikastetxeko Creator abiarazteko datuekin (`/lamb/v1/lti_creator/launch`). Ez sartu esteka hori ikasleen jardueretan.

## 6. Lehen eskola eman aurretik {#check}

1. Irakasle baten ohiko kontuarekin, egiaztatu erakundea, [sortu laguntzaile bat](/eu/guides/0.9/first-assistant/), egin datu sentikorrik gabeko galdera bat eta argitaratu laguntzailea.
2. Probako ikastaro batean, gehitu jardueren kanpoko tresna. Ireki irakasle gisa, konfiguratu txat bat laguntzaile horrekin eta gorde.
3. Sartu campusetik ikasle baten beste kontu batekin. Egiaztatu jardueraren izena, irakurri oharrak eta egin galdera bat. Egiaztatu erantzuna jasotzen duzula eta irakaslearen kontrolik ez dela ageri. Creator irekitzen bada, begiratu [zer tresna erregistratu duzun](/eu/guides/0.9/lti/).

## Pantaila-argazkiei buruz {#screenshots}

Pantaila-argazkiak 2026ko abenduaren 16an egin ziren, berezko txata duen LAMB 0.9ren aurrebistarekin ([`d6c85bdf`](https://github.com/Lamb-Project/lamb/commit/d6c85bdf54a0f55811dae7ba26eebc3315758cd5)). Kontuak eta kredentzialak asmatuak dira. Aurreko bertsioetan kontrolak bestelakoak izan daitezke.
