---
title: "Antolatu ebaluazio gainbegiratua"
description: "Jaso PDFa ikastarotik, berrikusi laguntzailearen nota eta iruzkinak, eta bidali irakaslearen kalifikazioa Moodlera."
translationKey: v09-supervised-assessment
weight: 220
---

**LAMB 0.9ren aurrebista · Irakasle eta ikasleentzat.** Ikasleak PDF bat entregatzen du campus birtualeko jarduera batean. Irakasleak erabakitzen du noiz ebaluatu, zer iruzkin egin eta noiz bidali nota. Irakasle-taldeak bakarrik ikus dezake ereduaren proposamena.

## Ikastaroa ireki aurretik {#before}

- Eskatu campuseko administratzaileari [jardueren tresna konektatzeko](/eu/guides/0.9/first-administration/#activity). Notak itzultzeko, gaitu kalifikazioa eta baimendu kanpoko tresnak puntuazioak bidaltzea. Erabili jardueraren esteka bera irakasleentzat eta ikasleentzat.
- Prestatu [errubrika duen laguntzaile bat eta argitaratu](/eu/guides/0.9/rubrics/). Egiaztatu eredua eta baimenak. Ebaluazioan, PDFtik ateratako testua konfiguratutako ereduari bidaltzen zaio. Izenak ere bidal daitezke. Erabili baimendutako zerbitzu bat eta kendu behar ez diren datu pertsonalak.
- Egin ariketa osoa probako ikastaro batean ikasle baten beste kontu batekin.

## Irakaslea · Konfiguratu jarduera {#setup}

1. Gehitu LAMBen kanpoko tresna ikastaroan, gorde eta ireki irakasle gisa. Hautatu erakundea, **Ebaluazio gainbegiratua** eta ebaluatzaile bat. Zerrenda hutsik badago, egiaztatu hautatutako erakundea, laguntzailea argitaratuta dagoela, zure baimenak eta lotutako errubrika.
2. Idatzi izenburua eta ikasleek irakurriko duten enuntziatua. Ariketa honetan, eskatu tokenizatzailearen komandoa, emaitza eta token kopuruaren azalpena.
3. Aukeratu non jasoko duen enuntziatua ebaluatzaileak. Gomendatutako aukerak ebaluatzailearen jarraibideei gehitzen die. Entrega bakoitzaren aurretik ere jar dezakezu. Hemen laguntzaileak dagoeneko badu enuntziatu osoa. Hautatu ez bidaltzeko aukera. Berrikusi ezarpen hori aurreko jardueretan.
4. Aukeratu banakako edo taldekako entrega. Taldeetarako, ezarri gehieneko kide kopurua 2 eta 20 artean. Ezarri epea pantailako ordu-eremuan, hautatu hizkuntza eta gorde. Jarduerak epea amaitu dela adierazten du. Une horretan sarbidea ixteko, konfiguratu erabilgarritasuna campusean ere.

{{< capture src="/eu/guides/0.9/img/assessment-setup.png" alt="Banakako tokenizazio-ariketa, enuntziatua laguntzailean sartuta eta epea 17:00etan Madrilen." caption="Irakasleak Madrilgo ordua ikusten du. Une berean 11:00ak dira Bogotan, 2029ko urtarrilaren 21ean." details="#screenshots" >}}

## Ikaslea · Entregatu PDFa {#submit}

Begiratu azala, goiburuak eta sinadura bidali aurretik. Ereduak erauzitako testuan dauden izenak, abizenak, telefono-zenbakiak eta identifikazio-zenbakiak jaso ditzake. Kendu lanerako behar ez direnak. [Erakundeak zer egiaztatzen duen](/eu/privacy/).

1. Ireki jarduera ikastarotik. Irakurri enuntziatua eta egiaztatu epea tokiko orduan. Esportatu testua hautatzeko aukera ematen duen PDF bat. Proba honetarako, erabili `Output: 2` besterik ez duen dokumentu bat.
2. Hautatu `tokens.pdf` eta egiaztatu fitxategiaren izena. Nahi baduzu, gehitu ohar bat irakaslearentzat. Sakatu **Bidali** eta itxaron baieztapenari. Ireki berriro jarduera entregatutako fitxategia egiaztatzeko.

{{< capture src="/eu/guides/0.9/img/assessment-submit.png" alt="Ikasleak tokens.pdf hautatu du eta ohar bat gehi dezake bidali aurretik." caption="Fitxategia hautatzean prest geratzen da. Bidali eta egiaztatu baieztapena." details="#screenshots" >}}

- **Taldeak.** Pertsona batek PDFa igo eta talde-kodea pribatuan partekatzen du. Besteek **Taldera elkartu** hautatu eta kodea sartzen dute. Egiaztatu izenak. Fitxategia igo duenak bakarrik ordezka dezake.
- **Ordezkapenak.** Erabili **Ordezkatu bidalketa** beste berrikuspen bat behar denean soilik. Aurreko nota kalifikazio-liburuan gera daiteke irakasleak berria bidali arte.
- **Fitxategiak.** Benetako PDF bat behar da, `.pdf` luzapenarekin. Word fitxategi baten izena aldatzeak ez du balio. Hemen ez dago karaktereen ezagutze optikorik. Eskaneatutako dokumentuak testu-geruza bat behar du. Fitxategiak igotzeko mugak eta ereduaren mugak instalazioaren eta hornitzailearen araberakoak dira. Txosten luze batek huts egiten badu, galdetu administratzaileari muga horiei buruz.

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
