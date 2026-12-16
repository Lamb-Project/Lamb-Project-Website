---
title: "Eman fitxategi bat bigarren laguntzaileari"
description: "Eman laborategiko araua tutoreari, alderatu erantzunak eta egiaztatu zer testu bidaltzen den."
translationKey: v09-files
weight: 30
needs: "[Lehen laguntzailea](/eu/guides/0.9/first-assistant/). Deskargatu orri honetako adibide-fitxategia."
result: "Badakizu zein laguntzailek duen araua eta fitxategiaren bidez azal dezakezu zergatik den epea 14:00etan."
---

## Irakurri adibide-fitxategia {#choose}

Fitxategi osoa esaldi bakarra da. Entregatzeko epea ematen du eta ez du ordezko kitaren prezioa aipatzen. Biei buruz galdetuko dugu.

{{< course-note label="Deskargatu field-course.txt" >}}
Ur laginak lau orduko epean iritsi behar dira laborategira.
{{< /course-note >}}

Oraingoan LAMBek **ohar osoa** bidaliko dio ereduari galderarekin batera. Ikasleek laguntzaileak aipatzen duen guztia ikus dezakete. Erabili ikasleekin eta ereduaren zerbitzuarekin parteka dezakezun materiala soilik.

## Sortu Field_tutor {#attach}

Erabili beharreko iturriak zehazten dituen aukera blokeatuta geratzen da lehen aldiz gordetzean. Gorde `Field_coach` alderatu ahal izateko. Sakatu **Sortu Laguntzailea**, eman `Field_tutor` izena, idatzi «Planifikatu lagin baten bilketa.» deskribapenean eta utzi **Eredu lehenetsia** hautatuta. Ordeztu sistemaren prompta.

> Galdetu zer ordutan bildu dudan ur lagina. Erabili erantsitako araua epea kalkulatzen laguntzeko. Fitxategian daturen bat falta bada, esan.

1. **RAG Prozesatzailea** eremuan, hautatu **Single File Rag**. RAG galdera bati erantzuteko erreferentzia-materiala emateko teknika da. Hemen zure fitxategia da erreferentzia.
2. Sakatu **Fitxategi Berria Igo** eta hautatu `field-course.txt`. Begiratu izenaren ondoko zirkulua markatuta dagoen.
3. **Prompt Txantiloia** eremuan, jarri fitxategia lehenik eta ikaslearen mezua ondoren. Kopiatu lerro hauek eta gorde.

```text
{context}

{user_input}
```

{{< capture src="/eu/guides/0.9/img/teacher-file.png" alt="Field_tutor laguntzailean Single File Rag eta field-course.txt hautatuta." caption="Erreferentzia laguntzailearen parte da. Tutore honekin hasitako txat berri bakoitzak erabil dezake." >}}

## Egin galdera bera bi laguntzaileei {#compare}

Hasi txat berri bat laguntzaile bakoitzarekin eta galdetu hau.

> 10:00etan bildu dut lagina. Noiz arte daukat entregatzeko?

`Field_coach` laguntzaileak laborategiko araua eskatu beharko luke. `Field_tutor` laguntzaileak lau ordu gehitu eta epea **14:00etan** zergatik amaitzen den azal dezake. Kasualitatez asmatu duela iruditzen bazaizu, eskatu araua hitzez hitz emateko. Alderatu fitxategiarekin.

{{< capture src="/eu/guides/0.9/img/teacher-answer.png" alt="Field_tutor laguntzailearekiko txata eta epeari buruzko erantzuna." caption="Tokiko simulagailu baten proba-erantzuna da. Berriro hasteko, sakatu New, Chat History atalean." >}}

## Egiaztatu fitxategia edo aldatu {#manage}

Erantzuna okerra bada, ireki gordetako laguntzailea eta egiaztatu fitxategiaren izena eta bi markatzaileak. Dokumentu luzeetarako, aurrerago [pasarte egokiak bilatu](/eu/guides/0.9/knowledge/) ahal izango dituzu.

{{% details title="PDF bat edo bestelako fitxategi bat erabiltzeko" closed="true" %}}

Igo testua hautatzeko aukera ematen duen PDF bat edo aukeratu lehendik dagoen erreferentzia. TXT, Markdown, JSON eta DOCX ere onartzen dira. Erabili testu-ezagutza eskaneatutako orriekin. Diagrametarako, eman deskribapen bat edo erabili irudiak ulertzen dituen eredu bat.

Ireki **Ezagutza Iturriak → Nire fitxategiak**. Bilatu izenaren arabera eta aukeratu **Ikusi**. PDFa bada, begiratu erauzitako testua. **Deskargatu** aukerak jatorrizkoa berreskuratzen du. Aurrebista fitxategia baino laburragoa izan daiteke.

{{< capture src="/en/guides/0.9/img/reference-preview.png" alt="PDF labur batetik erauzitako testua, Nire fitxategiak atalean." caption="Adibideak «Study trees.» besterik ez du. Egiaztatu zure fitxategiko ekuazioak, zenbakiak eta unitateak." >}}

PDF edo irudi bat aldatzeko, igo beste izen batekin, hautatu laguntzailean eta probatu berriro. Gorde aurrekoa erreferentzia guztiak aldatu arte. Ezabatzea behin betikoa da eta estekak hauts ditzake.

[Erreferentziaren mugak](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/single-file-sources.md#limits) 100.000 karaktere erauzi edo 25 megapixel dira. Erakundeak eta ereduak muga txikiagoak ezar ditzakete.

{{% /details %}}
