---
title: "Antolatu ebaluazio gainbegiratua"
description: "Jaso PDFa ikastarotik, berrikusi laguntzailearen nota eta iruzkinak, eta bidali irakaslearen kalifikazioa Moodlera."
translationKey: v09-supervised-assessment
weight: 370
needs: "[Probatutako ebaluatzailea](/eu/guides/0.9/evaluator/), argitaratzeko baimena eta ikasle bat matrikulatuta duen proba-ikastaroa."
result: "Badakizu zer ikus dezakeen ikasleak berrikuspenaren ondoren eta nota ikastaroko kalifikazio-liburura iritsi den."
---

**Ebaluazio gainbegiratuan** zuk erabakitzen duzu noiz egin ebaluazioa, zer iruzkin eman eta noiz bidali nota. Ereduaren proposamena pribatua da lana berrikusi eta zer partekatu erabaki arte.

## Ikastaroa ireki aurretik {#before}

- Eskatu campuseko administratzaileari jardueren tresna konektatzeko. Notak itzultzeko, gaitu kalifikazioa eta baimendu kanpoko tresnak puntuazioak bidaltzea. Erabili jardueraren esteka bera irakasleentzat eta ikasleentzat.
- Prestatu [errubrika duen laguntzaile bat eta argitaratu](/eu/guides/0.9/rubrics/). Egiaztatu eredua eta baimenak. Ebaluazioan, PDFtik ateratako testua konfiguratutako ereduari bidaltzen zaio. Izenak ere bidal daitezke. Erabili baimendutako zerbitzu bat eta kendu behar ez diren datu pertsonalak.
- Egin ariketa osoa probako ikastaro batean ikasle baten beste kontu batekin.

## Irakaslea · Konfiguratu jarduera {#setup}

1. Gehitu LAMBen kanpoko tresna ikastaroan, gorde eta ireki irakasle gisa. Hautatu erakundea, **Ebaluazio gainbegiratua** eta ebaluatzaile bat. Zerrenda hutsik badago, egiaztatu hautatutako erakundea, laguntzailea argitaratuta dagoela, zure baimenak eta lotutako errubrika.
2. Idatzi izenburua eta ikasleek irakurriko duten enuntziatua. Ariketa honetan, eskatu tokenizatzailearen komandoa, emaitza eta token kopuruaren azalpena.
3. Aukeratu non jasoko duen enuntziatua ebaluatzaileak. Gomendatutako aukerak ebaluatzailearen jarraibideei gehitzen die. Entrega bakoitzaren aurretik ere jar dezakezu. Hemen laguntzaileak dagoeneko badu enuntziatu osoa. Hautatu ez bidaltzeko aukera. Berrikusi ezarpen hori aurreko jardueretan.
4. Aukeratu banakako edo taldekako entrega. Taldeetarako, ezarri gehieneko kide kopurua 2 eta 20 artean. Ezarri epea pantailako ordu-eremuan, hautatu hizkuntza eta gorde. Jarduerak epea amaitu dela adierazten du. Une horretan sarbidea ixteko, konfiguratu erabilgarritasuna campusean ere.

{{< capture src="/eu/guides/0.9/img/assessment-setup.png" alt="Banakako tokenizazio-ariketa, enuntziatua laguntzailean sartuta eta epea 17:00etan Madrilen." caption="Irakasleak Madrilgo ordua ikusten du. Une berean 11:00ak dira Bogotan, 2029ko urtarrilaren 21ean." details="#screenshots" >}}

## Prestatu proba-entrega bat {#submit}

Eman ikasleei [PDFa entregatzeko ikaslearen gida](/eu/guides/0.9/student-submission/). Azaldu zer datu pertsonal kendu behar dituzten. Testuko izenak, telefonoak eta identifikazio-zenbakiak eredura irits daitezke. Begiratu lehenik [datuen politika](/eu/privacy/).

Berrikuspena probatzeko, eskatu proba-ikasle bati `Output: 2` testua soilik duen `tokens.pdf` fitxategia entregatzeko. Egiaztatu fitxategia irakaslearen panelean agertzen dela. Taldeko lanetan berrikusi kideak. Entrega egin duenak bakarrik ordezka dezake fitxategia.

## Irakaslea · Berrikusi eta gorde {#review}

1. Ireki berriro jarduera, markatu entrega eta sakatu **Ebaluazio Automatikoa**. Itxaron emaitzari. Sakatu **Ikusi** ereduaren iruzkinak irakurtzeko eta jatorrizko PDFarekin alderatzeko.
2. [Adibideko errubrikak](/eu/guides/0.9/rubrics/#score) **3/10** ematen du emaitza besterik ez dagoenean. Berrikusi irizpide bakoitza, baita testua ateratzean galdu diren irudietako ebidentziak ere.
3. Sakatu **Nota Editatu**, sartu 0tik 10era arteko azken nota eta idatzi ikaslearentzako iruzkina. Sakatu **Gorde**. Berrikuspena LAMBen gordeko da.

{{< capture src="/eu/guides/0.9/img/assessment-review.png" alt="Sam Costaren entrega, 3ko nota eta bigarren tokena azaltzeko eskaera." caption="Azken iruzkina irakaslearena da. Berrikusi nota bidali aurretik." details="#screenshots" >}}

## Irakaslea · Itzuli nota {#return}

Sakatu **Notak Moodle-ra Bidali**. Berrikusi ikasle bakoitzaren emaitza eta egiaztatu ikastaroko kalifikazio-liburua. LTI 1.1ekin, jarduerak kalifikazioak bidaltzeko helbide bat behar du. LTI 1.3rekin, campusak kalifikazio-zerbitzua (AGS) baimendu behar du. Campusak jardueraren eskalara egokitzen du nota. Moodleko beste proba batean, **8,9/10** nota **89/100** gisa agertu zen.

**Ikaslea.** Ireki berriro jarduera irakasleak nota argitaratutakoan. Berretsitako nota eta irakaslearen iruzkina ikusiko dituzu. Oraindik argitaratu gabe badago, galdetu irakasleari. Kalifikazio-liburuak eta jarduerak eskala desberdinak erakuts ditzakete.

## Zerbait gaizki badoa {#help}

| Arazoa | Hurrengo urratsa |
|---|---|
| PDFak ez du testu irakurgarririk | Esportatu testua duen PDF bat, egiaztatu esaldi bat kopia dezakezula eta ordezkatu fitxategia. |
| Egoeraren kontsulta eten da | Sakatu **Egiaztatu ebaluazioaren egoera** beste ebaluazio bat hasi aurretik. Konexioa galdu bada, lehenengoak martxan jarrai dezake. |
| Ebaluazioak huts egin du edo ez dago baliozko notarik | Berrikusi PDFa eta, eskura badago, ereduaren erantzuna. Egiaztatu ebaluatzailea, errubrika eta hornitzailea. Zuzendu arazoa berriro saiatu aurretik edo sartu eskuz berrikusitako nota. |
| Campusak ez du nota onartu | Egiaztatu baimenak, sartu ikastarotik eta eskatu eragindako ikasle bakoitzari jarduera irekitzeko kalifikazioak gaitu ondoren. Bidali berriro eta egiaztatu kalifikazio-liburua. |

## Pantaila-argazkiei buruz {#screenshots}

Pantaila-argazkiak 2026ko abenduaren 16an egin ziren, berezko txata duen LAMB 0.9ren aurrebistarekin ([`d6c85bdf`](https://github.com/Lamb-Project/lamb/commit/d6c85bdf54a0f55811dae7ba26eebc3315758cd5)). Asmatutako kontuak, benetako PDF bat eta tokiko eredu-simulagailua erabili ziren. Noten bidalketa bereizita egiaztatu zen Moodle 4.5 erabiliz.
