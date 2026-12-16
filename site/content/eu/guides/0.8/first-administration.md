---
title: "Konfiguratu lehen erakundea"
description: "Sartu guneko administrazioan, aukeratu ikastetxeko arduraduna, konektatu eredu bat eta probatu ikastaro bat bi konturekin."
translationKey: v08-first-administration
weight: 9
---

**LAMB 0.8 · Guneko eta ikastetxeko administratzaileentzat.** [Instalazioa](/eu/guides/0.8/installation/) amaitutakoan, hasi hemen. Campus Nord eta probako ikastaro bat erabiliko ditugu.

## 1. Sartu guneko administratzailearen kontuarekin {#sign-in}

Ireki LAMBen helbide publikoa. Creator-en sartzeko, erabili lehen aldiz abiaraztean `OWI_ADMIN_EMAIL` eta `OWI_ADMIN_PASSWORD` aldagaiei emandako helbide elektronikoa eta pasahitza. **Administrazioa** ikusten ez baduzu, egiaztatu zer konturekin sartu zaren inori alta eman aurretik.

Sistemaren erakundea sortuta dago dagoeneko. Erakunde bateko kideek ereduen konfigurazioa eta administrazioa partekatzen dituzte. Arau berak dituzten irakasle gutxi batzuekin probatzeko, sistemaren erakundea eta irakasleen ohiko kontuak erabil ditzakezu. Campus Nordek administratzaile, sarbide-arau edo ereduetarako aurrekontu propioa behar badu, sortu erakunde bat ikastetxearentzat. Erakunde berean hainbat ikastaro egon daitezke.

## 2. Izendatu ikastetxeko administratzailea {#school}

1. Joan **Administrazioa → Erabiltzaile Kudeaketa → Sortu Erabiltzailea** atalera. Sortu Creator-eko kontu arrunt bat sistemaren erakundean ikastetxea kudeatuko duen pertsonarentzat. Adibidean, Marta da. Dagoeneko kontua badu, saltatu urrats hau.
2. Joan **Administrazioa → Erakundeak → Sortu Erakundea** atalera. Idatzi Campus Nord eta identifikatzaile bakarra, adibidez `science-eu`. Erabili letra xeheak, zenbakiak eta marratxoak.
3. Hautatu Marta. Gordetzean, haren kontua Campus Nordera **lekualdatuko da**, eta hango administratzailea izango da. Guneko administratzaileek sistemaren erakundean jarraitu behar dute. Eremua hutsik utziz gero, geroago aukeratu ahal izango duzu administratzailea ikastetxeko kideen zerrendan.
4. Utzi izen-ematea desgaituta proban. Kopiatu sistemaren konfigurazioa soilik ikastetxeak hornitzaile horiek **eta haien kredentzialak** erabiltzeko baimena badu. Kopia behin egiten da. Gorde, itxi saioa eta sartu Martaren kontuarekin.

{{< capture src="/eu/guides/0.8/img/first-school.png" alt="Campus Nordeko inprimakia, Marta hautatuta, izen-ematea desgaituta eta kopia gaituta." caption="Erabili beste kontu bat ikastetxea kudeatzeko." details="#screenshots" >}}

Bertsio honetan, erabili **Signup Configuration** ataleko laukia. Ezaugarrien zerrendako bigarren laukiak ez du inprimaki honetako izen-ematea kontrolatzen.

## 3. Egiaztatu eredu bat {#model}

Joan **Erakunde Admin → Settings → API** atalera. Egiaztatu baimendutako hornitzailea, zerbitzariaren helbidea eta kredentzialak. Ikastetxeak konexiorik ez badu, konfiguratu guneko administratzailearekin. Egiaztatu konexioa eta gaitu gutxienez eredu bat **Manage Models** aukerarekin. Zerrenda hutsik badago, egiaztatu LAMB hornitzailearekin konekta daitekeela eta ereduen zerrenda irakur dezakeela.

**Global Default Model** atalean, hautatu hornitzailea eta ondoren gaitutako ereduetako bat. Sakatu **Commit Changes** eta ireki berriro orria hautatutakoa egiaztatzeko. Erakundeak eredu hori erabiliko du besterik eskatzen ez denean.

{{< capture src="/eu/guides/0.8/img/first-model.png" alt="Hornitzailearen eta ereduaren eremuetan openai eta gpt-4o ageri dira." caption="Tokiko simulagailu baten balioak dira. Hautatu bidaliko diren materialak jasotzeko baimena duen hornitzailea." details="#screenshots" >}}

## 4. Konektatu jardueren tresna {#activity}

**LTI 1.1** erabiltzeko, sartu berriro guneko administratzailearen kontuarekin. **Administrazioa → LTI Settings** atalean, ezarri eta gorde kontsumitzailearen gakoa eta partekatutako sekretua.

Helarazi abiarazteko URLa, gakoa eta jatorrizko sekretua campus birtualeko administratzaileari kanal seguru baten bidez. Sartu balio berak campuseko kanpoko tresnan. Pantailako izartxoek ez dute sekretu gisa balio.

{{< capture src="/eu/guides/0.8/img/first-activity-tool.png" alt="Abiarazteko URLa, adibideko gakoa eta ezkutatutako sekretua." caption="Argitaratutako bertsioan localhost ager daiteke. Gehitu /lamb/v1/lti/launch gunearen HTTPS helbide publikoari eta probatu campusetik." details="#screenshots" >}}

Ikusi [Moodleko eremuak](/eu/guides/0.8/moodle/). Ikastaroko tresnak, ikastetxeko Creator estekak eta banaka argitaratutako laguntzaileek sarbide-datu desberdinak dituzte.

## 5. Eman sarbidea irakasleei {#teachers}

- **Pasahitza.** Sortu kontua Campus Norden edo gaitu erakunde horretan izena emateko aukera eta eman irakasleari izena emateko gakoa pribatuan. Erabili 8 eta 64 karaktere artean, azenturik gabeko letra latinoak, zenbakiak, marratxoak eta azpimarrak. Lehen eta azken karaktereek letrak edo zenbakiak izan behar dute.
- **Creator-erako esteka propioa.** Ikastetxeko ezarpenetan, konfiguratu LTI Creator bere gako eta sekretuarekin. Erregistratu beste kanpoko tresna bat irakasleentzat, ikastetxeko Creator abiarazteko datuekin (`/lamb/v1/lti_creator/launch`). Ez sartu esteka hori ikasleen jardueretan.

## 6. Lehen eskola eman aurretik {#check}

1. Irakasle baten ohiko kontuarekin, egiaztatu erakundea, [sortu laguntzaile bat](/eu/guides/0.8/first-assistant/), egin datu sentikorrik gabeko galdera bat eta argitaratu laguntzailea.
2. Probako ikastaro batean, gehitu jardueren kanpoko tresna. Ireki irakasle gisa, konfiguratu txat bat laguntzaile horrekin eta gorde.
3. Sartu campusetik ikasle baten beste kontu batekin. Egiaztatu jardueraren izena, irakurri oharrak eta egin galdera bat. Egiaztatu erantzuna jasotzen duzula eta irakaslearen kontrolik ez dela ageri. Creator irekitzen bada, begiratu [zer tresna erregistratu duzun](/eu/guides/0.8/lti/).

## Pantaila-argazkiei buruz {#screenshots}

Pantaila-argazkiak 2026ko abenduaren 15ean egin ziren [LAMB v0.8](https://github.com/Lamb-Project/lamb/tree/v0.8) erabiliz (`ab4dafa4`). Datuak eta kredentzialak asmatuak dira. Bertsio honetan eremu batzuk ingelesez daude.
