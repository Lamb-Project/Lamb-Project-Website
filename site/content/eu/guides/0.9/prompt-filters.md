---
title: "Eman elkarrizketa bakoitzari bere balioak prompt-iragazkiekin"
description: "Idatzi {{RANDOM:25-70}} bezalako markatzaileak laguntzaile baten jarraibideetan, elkarrizketa bakoitzak bere zenbakiak jaso ditzan: beste bezero bat, beste aurrekontu bat edo beste ariketa bat ikasle bakoitzarentzat, elkarrizketa osoan finko."
translationKey: v09-prompt-filters
weight: 2
---

**Irakasleentzat.** Prompt-iragazki batek laguntzaile baten jarraibideetan balioak betetzen ditu elkarrizketa bat hasten denean. LAMB 0.9rekin datorren iragazkiarekin, `{{RANDOM:25-70}}` idazten duzu sistemaren prompt-ean, eta elkarrizketa berri bakoitzak 25 eta 70 arteko bere zenbaki osoa jasotzen du. Zenbakia ez da aldatzen elkarrizketa horretan zehar.

Pantaila-argazkiak benetakoak dira, 0.9 hautagai-bertsioarenak, asmatutako erakunde eta irakasle batekin. Interfazea ingelesez erakusten dute; gida honetako izenak interfazeak euskaraz dituenak dira. [Pantaila-argazkiei buruz](#screenshots).

## Zertarako balio duen {#uses}

- **Rol-joko bat, aldi bakoitzean kasu desberdin batekin.** Ikasleek bezero bati elkarrizketa egiten diote: bati 4 langile eta 46.000 euro dituen okindegi bat tokatzen zaio; hurrengoari, 11 langile eta 30.000 euro.
- **Ariketa bat, datu desberdinekin ikasle bakoitzarentzat.** Problema bera, beste datu batzuekin, ikasleek erantzun bakarra kopiatu ez dezaten.
- **Kasu praktiko bat, beste abiapuntu batekin.** Aurrekontu bat, epe bat edo populazio-tamaina bat, zuk aukeratutako mugen barruan zozketatuta.

## Hasi aurretik {#before-you-start}

- Zure erakundeak **LAMB 0.9** erabiltzen du.
- Laguntzailea LAMB Creator-en edita dezakezu. Iragazkia laguntzailearen formularioko **Modu Aurreratua** atalean dago.

## Gehitu prompt-iragazki bat {#add}

1. Ireki laguntzailea eta bere **Editatu** fitxa, edo **Sortu Laguntzailea** berri baterako. Aktibatu **Modu Aurreratua**. Eskuinean **Prompt-iragazkiak** panela agertzen da.
2. **Sistema Prompta** eremuan, idatzi markatzaile bat balio bakoitza joango den tokian: `{{RANDOM:minimoa-maximoa}}`. Adibidez:

   ```text
   You play the owner of a small bakery who wants a web shop. Students interview you
   to find out what you need. Stay in role and answer only what you are asked.

   Your facts for this conversation: you have {{RANDOM:3-12}} employees, a budget of
   {{RANDOM:25-70}} thousand euros, and you need the shop running in {{RANDOM:2-9}} months.
   Do not say that these values were assigned to you.
   ```

3. **Prompt-iragazkiak** atalean, aukeratu **Gehitu ausazko zenbaki osoak**. Iragazkia zerrendan agertzen da **1. Ausazko zenbaki osoak** gisa, markatuta.
4. Aukeratu **Ikusi adibidea**. Panelak jarraibideak erakusten ditu zozketa posible batekin. Aurrebistak ez du ezer aldatzen: idatzi zenituen jarraibideak eta benetako elkarrizketak berdin geratzen dira.
5. Gorde laguntzailea (**Aldaketak Gorde**, edo sortzeko botoia berria bada).

{{< capture src="/images/guides/0.9/prompt-filters-editor.png" alt="Laguntzailearen editorea Advanced Mode moduan: okindegi bateko jabearekin egiten den rol-joko baten sistemaren prompt-a, hiru RANDOM markatzailerekin, eta eskuinean Prompt filters panela, Random integers iragazki batekin eta markatzaileak 4, 46 eta 8 bihurtu diren lagin batekin" caption="Elkarrizketatu beharreko okindegiko jabea. Eskuineko lagina zozketa posible bat da. LAMB 0.9, asmatutako datuak." >}}

{{< capture src="/images/guides/0.9/prompt-filters-panel.png" alt="Prompt filters panela bakarrik: azalpena, markatzailearen sintaxia, Random integers iragazki markatua Move up, Move down eta Remove botoiekin, Add random integers eta Preview sample botoiak, eta lagin-testua" caption="Prompt filters panela. Lagina ez da inon gordetzen." >}}

## Arauak {#rules}

- **Markatzailea sistemaren prompt-ean doa.** Prompt-txantiloian dagoen markatzaile bat, edo iragazkirik gabeko laguntzaile baten sistemaren prompt-ean dagoena, idatzita dagoen bezala iristen da eredura.
- **Zenbaki osoak bakarrik.** Bi mugak barne daude, negatiboak izan daitezke eta edozein ordenatan idatz daitezke: `{{RANDOM:70-25}}` eta `{{RANDOM:25-70}}` berdin dabiltza.
- **Markatzaile bakoitzak bere zenbakia zozketatzen du.** Muga berak dituzten bi markatzailek bi zenbaki desberdin eman ditzakete. Ezin da zozketatutako balio bat bi tokitan errepikatu.
- **Balioak elkarrizketa hastean zozketatzen dira, eta ez dira aldatzen elkarrizketan zehar.** LAMBek elkarrizketa horretarako jarraibideak bere balioekin gordetzen ditu, eta mezu guztietan erabiltzen ditu.
- **Elkarrizketa berri batek berriro zozketatzen du,** ikasle berarentzat ere bai.
- **Laguntzaileak balioak esan ditzake, eskatzen bazaizkio.** Ausazko iturri seguru batetik datoz, beraz inork ezin ditu aurreikusi, baina ez dira sekretuak. Adierazi laguntzaileari jarraibideetan nola tratatu behar dituen, adibideak bere azken esaldiarekin egiten duen bezala.
- **Aldaketa bat geroago hasten diren elkarrizketei aplikatzen zaie.** Dagoeneko martxan dagoen elkarrizketa batek hasi zeneko jarraibideak gordetzen ditu.
- **Mugak.** Gehienez 100 markatzaile, 100.000 karaktere arteko jarraibideak, eta mugak bilioi negatibo eta bilioi positibo artean. LAMBek irakurri ezin duen markatzaile batek gordetzea eragozten du, mezu honekin: "Invalid random marker. Use {{RANDOM:minimum-maximum}} with integer bounds."

## Egiaztatu ikasleek erabili aurretik {#check}

1. Sakatu **Ikusi adibidea** zenbait aldiz: zozketa bakoitzak onartuko zenukeen kasu bat eman behar du.
2. Laguntzailearen **Txata** fitxan, hasi bi elkarrizketa berri eta galdetu balioei buruz: desberdinak izan behar dute bi elkarrizketen artean, eta berdin mantendu bakoitzaren barruan.
3. **Tests** atalean, proba-exekuzio bakoitzak bere balioak zozketatzen ditu. Idatzi tarteko edozein baliorekin balio duten espero diren erantzunak, adibidez "eman zitzaion aurrekontua erabiltzen du eta ez du aldatzen elkarrizketan zehar", zenbaki baten ordez.

## LAMB LEGATUSekin edo komando-lerroarekin {#legatus-cli}

- **LAMB LEGATUS:** eskatu, adibidez: "Aktibatu ausazko balioak client_interview laguntzailean". Aldaketa proposatzen du eta zure onarpenaren zain geratzen da. "Desaktibatu ausazko balioak" berdin dabil.
- **Komando-lerroa:** `lamb assistant create` eta `lamb assistant update` komandoek `--random-filter` onartzen dute iragazkia aktibatzeko eta `--no-random-filter` desaktibatzeko, eta `lamb assistant preview-filters` komandoak zozketa posible bat erakusten du, **Ikusi adibidea** botoiak bezala:

  ```text
  lamb assistant update 42 --system-prompt 'Client age: {{RANDOM:25-70}}' --random-filter
  lamb assistant update 42 --no-random-filter
  lamb assistant preview-filters 42
  ```

## Oraindik egiten ez duena {#limits}

- **Ausazko zenbaki osoak dira iragazki bakarra** 0.9 bertsioan. Zerrenda geroago beste mota batzuk onartzeko pentsatuta dago.
- **Ezin duzu ikusi ikasle bati zein balio tokatu zitzaizkion.** Pantaila batek ere ez ditu erakusten elkarrizketa baten balioak.
- **Ikasleen txateko bi aukera desaktibatuta egon behar dute.** Aldi baterako txatek eta ikasleak definitutako sistemaren prompt pertsonal batek errore batean amaitzen dute laguntzaileekin. Zure administratzaileak bi baimenak desaktibatzen ditu ikasleen txataren administrazioan ([bertsioaren oharrak](/eu/releases/0.9/#upgrade-notes)).
- **LAMBi zuzenean deitzen dioten programek** elkarrizketa, edo finkatutako jarraibideak, gorde behar dituzte mezu batetik hurrengora ([bertsioaren oharrak](/eu/releases/0.9/#prompt-lifecycle)).

**Espero den emaitza:** zure laguntzaileak elkarrizketa berri bakoitzari bere balioak ematen dizkio, balioak elkarrizketa baten barruan mantentzen dira, eta egiaztatu duzu zozketa bakoitzak kasu onargarri bat ematen duela.

## Pantaila-argazkiei buruz {#screenshots}

Irudiak LAMB 0.9ren benetako pantaila-argazkiak dira (`v0.9-dev.1` bertsio-etiketa), 2026ko azaroaren 29an garapen-adarra exekutatzen zuen proba-hedapen batean ateratakoak. Erakundea, irakaslea eta laguntzailea asmatuak dira. Argazkiak ateratzean ez zen ezer bidali inongo eredura.
