---
title: Ekarri AA zure ikastarora
description: Irakaskuntza-helburu batetik probatutako ikaskuntza-laguntzaile batera iristeko bide praktikoa.
translationKey: teaching
weight: 1
---

LAMBek ingurune bat ematen die irakasleei RAG ikaskuntza-laguntzaileak sortzeko, errubriketan oinarritutako aurre-ebaluazioa (PRE) prestatzeko, eta beren jarduerak aztertu eta hobetzeko, LAMB LEGATUSekin eta irakaslearen Moodle ikastaroekiko aukerako konexio batekin. Ikasleek instituzioaren LMStik atzitzen dituzte konfiguratutako tresnak, Moodle edo Canvas barne, LTI bidez. Laguntzaile bat web-interfaze batean presta dezakezu, aplikazio-koderik idatzi gabe.

**0.9 aurrebista erabiltzen ari zara?** [Sortu tutore bat](/eu/guides/0.9/first-assistant/), [probatu](/eu/guides/0.9/testing/), [lan egin taldean](/eu/guides/0.9/teams/) edo [ebaluatu PDF bat](/eu/guides/0.9/supervised-assessment/). Ondorengo adibideek [0.8 edizioa](/eu/guides/0.8/) erakusten dute.

## Ikastaro-materialetatik sortutako RAG laguntzaileak {#rag-assistants-from-course-materials}

Berreskurapenaz aberastutako sorkuntzak (RAG) hautatutako iturrietako pasarte esanguratsuak ematen dizkio laguntzaile bati, erantzuten duenean. Erabili zure ikastaroko irakurgaien, erreferentzia-dokumentuen edo irakaskuntza-materialen inguruko laguntzaile bat eraikitzeko.

Zuk zehazten dituzu haren rola eta jarraibideak, eskuragarri dagoen eredu bat aukeratzen duzu eta iturriak konektatzen dituzu. Instituzioak kudeatzen ditu baimendutako ereduak eta sarbidea. Probatu bai berreskuratzea, bai sortutako erantzuna: pasarte esanguratsu bat berreskuratzeak ez du bermatzen erantzunak hura zuzen erabiltzen duenik.

{{< capture src="/images/guides/kb-query.png" alt="Ezagutza Basearen Xehetasunak orria, ikastaroaren erreferentzia-kodeari eta tutoretza-orduei buruzko kontsulta batekin, eta ikastaroko apunteetatik berreskuratutako pasartearekin" caption="Berreskuratzea egiaztatzen: kontsultak ikastaroko apunteetako pasartea itzultzen du. LAMB 0.8, erakusteko datuak." >}}

[Konektatu eta egiaztatu zure materialak →](/eu/guides/knowledge/)

[Ikerketa: hezkuntza-terminologiaren berreskuratzea hobetzea →](/eu/research/#improving-retrieval-for-educational-terminology)

## Errubriketan oinarritutako aurre-ebaluazioa (PRE) {#rubric-based-pre-assessment-pre}

Sortu ikasleen lanari errubrika bat aplikatzen dion eta berrikusteko atzeraelikadura edo ebaluazio-proposamen bat prestatzen duen laguntzaile bat. PREk irakaslearen ebaluazio-prozesuari laguntzen dio: irakasleak proposamena ebaluatzen du eta erabakitzen du zer jakinarazi edo erregistratu.

LAMBek errubrikak sortzeko eta fitxategiak ebaluatzeko lan-fluxuak ditu. Zehaztu irizpideak, eman nahi duzun errubrika ebaluazio-laguntzaileari eta probatu bidalketa adierazgarriekin. Berrikusi atzeraelikadura eta proposatutako puntuazioak ikastaro batean erabili aurretik. Jarduerak kalifikazio bat itzultzen badio LMSari, egiaztatu bai irakaslearen berrikuspena, bai kalifikazio-liburuko emaitza.

{{< capture src="/images/guides/pre-review.png" alt="Irakaslearen ikuspegia fitxategien ebaluazioko jarduera batean: ikasle baten bidalketa bat AAren puntuazioarekin, AAren atzeraelikadurarako botoi tolestu bat, azken puntuazioa, eta kalifikazioak Moodlera sinkronizatzeko botoi bat" caption="Fitxategien ebaluazioko jarduera bat: AAk puntuazio bat eta atzeraelikadura proposatzen ditu irakaslearen errubrikarekin; irakasleak kalifikazioa berrikusi, onartu edo editatu egiten du, eta kalifikazio-liburura bidaltzen du. LAMB 0.8, 2026ko urriaren 16a, datu sintetikoak, LTI proba-tresna batekin Moodleren ordez." >}}

[Aukeratu ikastaroko jarduera eta LTI bidea →](/eu/guides/0.8/lti/#course-activities)

[Ikerketa: errubriketan oinarritutako AA ebaluazioaren kontzeptu-proba bat →](/eu/research/#ai-assisted-assessment-in-software-engineering)

## LAMB LEGATUS: irakaslearentzako agente bat {#lamb-legatus-an-agent-for-the-teacher}

LAMB LEGATUS LAMBen barruan eraikitako agente bat da. Hizkuntza-eredu batek, berez, testua idatzi besterik ez du egiten. LAMB LEGATUS haren inguruko egitura (harness) da: LAMBen zure lana irakurtzen eta aldatzen duten eta zure Moodle ikastaroa irakurtzen duten tresnak, zure kontuaren baimenak, eta ereduak saltatu ezin duen onarpen-urrats bat. Izena legatus erromatarretik dator, Senatuaren izenean jarduten zuen ordezkaritik.

Hizkera arruntean deskribatzen duzu zer nahi duzun, eta zu zauden orriaren ondoan lan egiten du:

- **Elkarrizketaren bidezko diseinua:** sortu laguntzaile bat, hobetu haren jarraibideak, prestatu ezagutza-base bat edo errubrika bat.
- **Probak barnean:** proba-kasuak proposatzen ditu, zuk onartzen duzunean gordetzen ditu, exekutatu egiten ditu eta erantzun bakoitzaren bere ebaluazioa ematen du, zuk egiazta dezazun.
- **Zure Moodle ikastaroa, eskura:** Moodlerekiko konexioarekin, zure ikastaroko baliabideak zerrendatzen eta irakurtzen ditu, eta zuk aukeratzen dituzunak inportatzen ditu.
- **Ikaskuntza-eszenatokiak:** deskribatu behin zure publikoa, helburua eta mugak, eta elkarrizketa berriak hortik abiatuko dira.

**Zure lana aldatu aurretik galdetu egiten du.** Laguntzaile bat sortzea, eguneratzea, argitaratzea edo ezabatzea, ezagutza-base bat, errubrika bat edo ikaskuntza-eszenatoki bat aldatzea, eta Moodleko inportazio edo idazketa oro onarpen-txartel baten zain geratzen dira; zuk onartzen duzun aldaketa da LAMBek egiten duena. Irakurtzeak, eta probak gordetzeak, exekutatzeak eta ebaluatzeak, ez dute txartelik behar. Zure erakundeak aukeratzen du erabiltzen duen eredua.

{{< capture src="/images/guides/legatus-improve-prompt.png" alt="LAMB LEGATUS panela Ikaskuntza Laguntzaileak zerrendaren ondoan, laguntzaile baten jarraibideak eguneratzeko onarpen-txartel batekin" caption="Laguntzaile baten jarraibideak eguneratzeko proposamen bat, irakaslearen onarpenaren zain. Oraindik ez da ezer aldatu. LAMB 0.8, erakusteko datuak." >}}

{{< capture src="/images/guides/legatus-tests-saved.png" alt="LAMB LEGATUSek laguntzailearen Tests fitxan gordetako hiru proba-kasu" caption="LAMB LEGATUSek proposatu eta irakasleak onartu ondoren gordetako proba-kasuak, exekutatu aurretik. Probak gordetzeak ez du onarpen-txartelik behar. LAMB 0.8, erakusteko datuak." >}}

[Lan egin LAMB LEGATUSekin →](/eu/guides/0.8/legatus/)

## Zure Moodle ikastaroa, konektatuta {#your-moodle-course-connected}

LAMB bi modutan konektatzen da Moodlerekin, eta **ez da Moodle pluginik behar** bietako batean ere.

- **Zure ikastaroko jarduerak.** LAMBen jarduerak Moodle ikastaro batera gehitzen dira Kanpoko tresna (External tool) gisa, LTI 1.1 estandarraren bidez: zure laguntzaileekin txat bat, errubrika batekin egindako fitxategien ebaluazioa eta, zure erakundeak konfiguratu duenean, [LLM sarbidea](/eu/institutions/ai-governance/), ikasleen beren tresnetarako gako pertsonalekin. Ikasleek ikastarotik irekitzen dituzte. Fitxategien ebaluazioan, irakasleak kalifikazioak berrikusten ditu eta Moodleko kalifikazio-liburura bidaltzen ditu. Argitaratutako laguntzaile bakar bat edo Creator sarbidea ere gehi daitezke LTI bidez; ikus [LTI gida](/eu/guides/0.8/lti/).
- **Zure ikastaroa, LAMB LEGATUSentzat.** Aukerako Moodle konektorearekin, zure Moodle kontua konektatzen duzu **Zure Moodle** orrian (LAMBen goiko barrako **Moodle** esteka). Orduan, LAMB LEGATUSek zure ikastaroak zerrenda ditzake, haien baliabideak irakurri eta hautatutako materiala ezagutza-base batera inportatu, Moodleren web-zerbitzu estandarren eta zure kontuaren baimenen bidez.

Zure LAMB administratzaileak gaitzen du konektorea, eta Moodlek zerbitzu estandarrak eskaini behar ditu. Konektoreak irakurri besterik ez du egiten, zure erakundeak foroetan mezuak argitaratzea edo kalifikazioak gordetzea baimentzen ez badu; kasu horretan, idazketa bakoitzak bere onarpena behar du, eta kalifikazioetan ikasle bakoitzeko onarpen bat. LAMB LEGATUSek irakurtzen dituen ikasleen izenak, mezuak eta kalifikazioak erakundeak konfiguratutako eredu-hornitzaileraino iristen dira; kanpoko hornitzaile batekin, zure instituziotik ateratzen dira. Erabili instituzioak onartutako datu- eta eredu-ezarpenak.

{{< capture src="/images/guides/connector-import-approval.png" alt="Zure Moodle orria, konektatuta, Moodleko karpeta batetik ezagutza-base bat sortzeko LAMB LEGATUSen onarpen-txartel baten ondoan; txartelak bi fitxategi zerrendatzen ditu" caption="Zure Moodle, konektatuta, eta Moodleko karpeta batetik egindako inportazio bat onarpenaren zain: txartelak iturria, helmuga eta fitxategi bakoitza zerrendatzen ditu. Erakusteko Moodle 4.5 eta LAMB 0.8, kontu sintetikoa." >}}

[Konektatu LAMB eta Moodle →](/eu/guides/0.8/moodle/)

## Aztertu eta ebaluatu laguntzailearen portaera {#analyse-and-evaluate-assistant-behaviour}

Erabili proba-kasu errepikagarriak eta gordetako emaitzak laguntzaile batek nola erantzuten duen aztertzeko. Jarduera-ikuspegiek eta analitikek erabilerari eta elkarrizketei buruz eskuragarri dagoen ebidentzia ematen dute, baimenen eta konfiguratutako berrikuspen-politikaren arabera. LAMB LEGATUSek ebidentzia hori interpretatzen eta hobekuntzak iradokitzen lagun dezake.

Alderatu benetako erantzunak zure ikaskuntza-helburuarekin eta errubrikarekin. Proben exekuzioak eta ikasleen jarduera ebidentzia mota desberdinak dira; erabilera-kopuru batek, berez, ez du frogatzen ikaskuntzarako onurarik.

{{< capture src="/images/guides/tests-result.png" alt="Laguntzailearen Tests fitxa, gordetako proba-kasu batekin eta haren exekuzioarekin; galdera eta laguntzailearen erantzuna erakusten ditu" caption="Gordetako proba-kasu bat eta RAG laguntzaile batekin egindako haren exekuzioa. Irakasleak erantzuna irakurtzen du eta ebaluazio bat erregistratzen du. LAMB 0.8, erakusteko datuak." >}}

[Probatu laguntzaile bat →](/eu/guides/testing/)

## Hasi irakaskuntza-helburu batekin {#start-with-a-teaching-purpose}

Laguntzaile batek lagun diezaieke ikasleei kontzeptu bat azaltzen trebatzen, ikastaroko apunteetan pasarte bat aurkitzen, edo galdera bat lantzen erantzuna berehala eman gabe. Irakaskuntza-diseinu posibleak dira hauek: haien kalitatea zure jarraibideen, iturrien, ereduaren eta proben araberakoa da.

Lehen jarduera baterako, mantendu helburua estu. Adibidez: “Lagundu ikasleei ikastaroaren eskuliburuko atal egokia aurkitzen eta beren hitzekin azaltzen.” Erabaki zer egin behar duen laguntzaileak erantzunik aurkitzen ez duenean.

## Lehen proiektu txiki bat {#a-small-first-project}

1. **Lortu sarbidea.** Zure instituzioak LAMB helbide bat edo abiarazte-esteka bat ematen du bere LMSan. Proiektuaren webgune publikoa ez da saioa hasteko zerbitzu partekatu bat.
2. **Sortu laguntzaile bat.** Eman helburu bat, jarraibideak eta instituzioak onartutako eredu bat.
3. **Gehitu ikastaro-materiala.** Konektatu eskuragarri dagoen ezagutza-base bat, eta egiaztatu nahi dituzun pasarteak berreskura daitezkeela.
4. **Probatu haren portaera.** Saiatu galdera arrunt batekin, materialek erantzuten ez duten galdera batekin eta eskaera engainagarri batekin. Irakurri erantzunak zeuk.
5. **Argitaratu ikastaro baterako.** Jarraitu zure instituzioaren LMS integrazioaren bideari eta egiaztatu sarbidea ikasle gisa.

[Sortu zure lehen laguntzailea →](/eu/guides/first-assistant/)

## Zure erabakia dena {#what-remains-your-decision}

Zuk aukeratzen dituzu ikaskuntza-helburua, ikasleek erabil ditzaketen materialak eta zer jotzen den erantzun erabilgarritzat. Dokumentuak emateak ez ditu bermatzen erantzun edo erreferentzia zuzenak. Azaldu ikasleei laguntzailearen rola eta eman arazoak jakinarazteko bide bat.

Eskuragarri dauden kontrolak eta baimenak zure instituzioan instalatutako berrikuspenaren eta konfigurazioaren araberakoak dira. Berrikusi AAk sortutako atzeraelikadura eta iradokizunak zure ikastaroaren ebaluazio-prozesuaren arabera.

## LAMB dagoeneko erabiltzen baduzu {#if-you-already-use-lamb}

- [Konektatu eta egiaztatu ikastaro-materialak](/eu/guides/knowledge/).
- [Eraiki proba-kasu multzo errepikagarri bat](/eu/guides/testing/).
- [Jarri laguntzaile bat eskuragarri zure LMSaren bidez](/eu/guides/publishing/).
- [Egiaztatu bertsioak eta funtzioen erabilgarritasuna](/eu/availability/).

Kontuetarako sarbideari eta ikastaroko baimenei buruz, jarri harremanetan zure instituzioko laguntza-taldearekin. Erreproduzi daitekeen produktu-arazo baterako, erabili [proiektuaren arazoen jarraipen-sistema](https://github.com/Lamb-Project/lamb/issues), ikastaroko eduki pribaturik edo kredentzialik sartu gabe.
