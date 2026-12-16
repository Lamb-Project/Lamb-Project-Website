---
title: "Konfiguratu lehen erakundea"
description: "Hasi saioa guneko administratzaile gisa, esleitu ikastetxea arduradun bati eta adostu campusarekin nola ireki LAMB ikastarotik."
translationKey: v09-first-administration
weight: 170
needs: "[Martxan dagoen instalazioa](/eu/guides/0.9/installation/) eta lehen abioan ezarritako administratzaile-kredentzialak."
result: "Ikastetxeak arduraduna du eta campuseko taldeak badaki zer tresna erregistratu."
---

**Sistemako administratzaile** gisa, aurrena erabaki nork kudeatuko duen ikastetxe bakoitza. Adibidean Campus Nord sortuko dugu eta Martari esleituko diogu. Arduraduna badu, bidali [erakundearen gida](/eu/guides/0.9/org-settings/).

## 1. Sartu guneko administratzailearen kontuarekin {#sign-in}

Ireki LAMBen helbide publikoa. Creator-en sartzeko, erabili lehen aldiz abiaraztean `LAMB_ADMIN_EMAIL` eta `LAMB_ADMIN_PASSWORD` aldagaiei emandako helbide elektronikoa eta pasahitza. **Administrazioa** ikusten ez baduzu, egiaztatu zer konturekin sartu zaren inori alta eman aurretik.

Sistemaren erakundea sortuta dago dagoeneko. Erakunde bateko kideek ereduen konfigurazioa eta administrazioa partekatzen dituzte. Arau berak dituzten irakasle gutxi batzuekin probatzeko, sistemaren erakundea eta irakasleen ohiko kontuak erabil ditzakezu. Campus Nordek administratzaile, sarbide-arau edo ereduetarako aurrekontu propioa behar badu, sortu erakunde bat ikastetxearentzat. Erakunde berean hainbat ikastaro egon daitezke.

## 2. Izendatu ikastetxeko administratzailea {#school}

1. Joan **Administrazioa → Erabiltzaile Kudeaketa → Sortu Erabiltzailea** atalera. Sortu Creator-eko kontu arrunt bat sistemaren erakundean ikastetxea kudeatuko duen pertsonarentzat. Adibidean, Marta da. Dagoeneko kontua badu, saltatu urrats hau.
2. Joan **Administrazioa → Erakundeak → Sortu Erakundea** atalera. Idatzi Campus Nord eta identifikatzaile bakarra, adibidez `science-eu`. Erabili letra xeheak, zenbakiak eta marratxoak.
3. Hautatu Marta. Gordetzean, haren kontua Campus Nordera **lekualdatuko da**, eta hango administratzailea izango da. Guneko administratzaileek sistemaren erakundean jarraitu behar dute. Eremua hutsik utziz gero, geroago aukeratu ahal izango duzu administratzailea ikastetxeko kideen zerrendan.
4. Utzi izen-ematea desgaituta proban. Kopiatu sistemaren konfigurazioa soilik ikastetxeak hornitzaile horiek **eta haien kredentzialak** erabiltzeko baimena badu. Kopia behin egiten da. Gorde erakundea.

{{< capture src="/eu/guides/0.9/img/first-school.png" alt="Campus Nordeko inprimakia, Marta hautatuta, izen-ematea desgaituta eta kopia gaituta." caption="Erabili beste kontu bat ikastetxea kudeatzeko." details="#screenshots" >}}

## 3. Utzi ereduaren konfigurazioa arduradunaren esku {#model}

Eman Martari Creator helbidea, erakundearen izena eta baimendutako hornitzailearen datuak kanal seguru batetik. Eskatu bere kontuarekin [eredu lehenetsia hautatu eta egiaztatzeko](/eu/guides/0.9/org-settings/#models). Jaso nor den kontsumoaren arduraduna eta zer datu bidal daitezkeen.

## 4. Konektatu jardueren tresna {#activity}

**LTI** campusak ikastarotik LAMB irekitzeko eta pertsonaren rola adierazteko erabiltzen duen estandarra da. Adostu bertsioa campuseko administratzailearekin. Jarraitu bertsio horretako jarraibideak soilik.

**LTI 1.1** erabiltzeko, sartu berriro guneko administratzailearen kontuarekin. **Administrazioa → LTI konfigurazioa** atalean, ezarri eta gorde kontsumitzailearen gakoa eta partekatutako sekretua.

Helarazi abiarazteko URLa, gakoa eta jatorrizko sekretua campus birtualeko administratzaileari kanal seguru baten bidez. Sartu balio berak campuseko kanpoko tresnan. Pantailako izartxoek ez dute sekretu gisa balio.

{{< capture src="/eu/guides/0.9/img/first-activity-tool.png" alt="Abiarazteko URLa, adibideko gakoa eta ezkutatutako sekretua." caption="Erabili gunearen HTTPS helbide publikoa eta gehitu /lamb/v1/lti/launch amaieran. Irudiko helbidea eta gakoa tokiko proba batekoak dira." details="#screenshots" >}}

Ikusi [Moodleko eremuak](/eu/guides/0.9/moodle/). Ikastaroko tresnak, ikastetxeko Creator estekak eta banaka argitaratutako laguntzaileek sarbide-datu desberdinak dituzte.

**LTI 1.3** erabiltzeko, jarraitu [campusa erregistratzeko urratsei](/eu/releases/0.9/#lti-13). Aurreko gakoa eta sekretua 1.1 bertsiorako soilik dira.

## 5. Eman sarbidea irakasleei {#teachers}

Adostu ikastetxeko administratzailearekin zer bide eskaini. Hark kudeatzen ditu erakundeko altak. Campuseko taldeak erregistratzen ditu kanpoko tresnak.

- **Pasahitza.** Sortu kontua Campus Norden edo gaitu erakunde horretan izena emateko aukera eta eman irakasleari izena emateko gakoa pribatuan. Erabili 8 eta 64 karaktere artean, azenturik gabeko letra latinoak, zenbakiak, marratxoak eta azpimarrak. Lehen eta azken karaktereek letrak edo zenbakiak izan behar dute.
- **Ikastarotik.** Eman irakasleari Campus Nordeko [sortzaile-kodea](/eu/guides/0.9/creator-codes/). Jarduerak eskatzen dionean sartuko du. Izena emateko gakoa beste bat da.
- **Creator-erako esteka propioa.** Ikastetxeko ezarpenetan, konfiguratu LTI Creator bere gako eta sekretuarekin. Erregistratu beste kanpoko tresna bat irakasleentzat, ikastetxeko Creator abiarazteko datuekin (`/lamb/v1/lti_creator/launch`). Ez sartu esteka hori ikasleen jardueretan.

## 6. Lehen eskola eman aurretik {#check}

Egiaztatu kanpoko tresna proba-ikastaro batean erabilgarri dagoela eta LAMB irekitzen duela. Antolatu [sarbide-proba erakundeko administratzailearekin](/eu/guides/0.9/organization-check/#verify), irakaslearen eta ikaslearen kontu bereiziekin. Kontrol berak agertzen badira, egiaztatu campusak bidalitako rolak eta [erregistratutako helbidea](/eu/guides/0.9/lti/#routes).

## Pantaila-argazkiei buruz {#screenshots}

Pantaila-argazkiak 2026ko abenduaren 16an egin ziren, berezko txata duen LAMB 0.9ren aurrebistarekin ([`d6c85bdf`](https://github.com/Lamb-Project/lamb/commit/d6c85bdf54a0f55811dae7ba26eebc3315758cd5)). Kontuak eta kredentzialak asmatuak dira. Aurreko bertsioetan kontrolak bestelakoak izan daitezke.
