---
title: "Gehitu eta egiaztatu ikastaroko materialak"
description: "Igo ohar bat, berreskuratu esaldi bat eta lotu ezagutza-basea laguntzaile berri bati."
translationKey: v09-knowledge
weight: 20
---

Berreskurapen bidez aberastutako sorkuntzan (RAG), LAMBek zure iturrietako pasarteak bilatzen ditu eta ereduari bidalitako eskaeran sartzen ditu. Hasi egiazta dezakezun esaldi batekin. Erabili erakundeak indexazio-zerbitzuetara eta ereduetara bidaltzeko baimendutako materiala bakarrik.

## 1. Prestatu iturri bat {#note}

Gorde esaldi hau `field-course.txt` izeneko testu arrunteko fitxategi batean. Ez idatzi ordezko tresneriaren prezioa. [Bigarren proba](/eu/guides/0.9/testing/) egiteko balioko dizu.

> Ur-laginek gehienez lau orduko epean iritsi behar dute laborategira.

## 2. Sortu eta bete ezagutza-basea {#ingest}

1. Ireki **Ezagutza Iturriak → Ezagutza Baseak → Ezagutza Basea Sortu**. Eman `Field course` izena, gehitu deskribapena eta berretsi. Adibidean `field_course` izenarekin gorde da.
2. Ireki eta hautatu **Gehitu edukia**. Aukeratu fitxategia eta testurako prozesadore bat, adibidez `simple_ingest`. Sakatu **Igo fitxategia** behin.
3. **Fitxategiak** atalean, itxaron prozesua amaitu arte. Huts egiten badu, begiratu lanaren xehetasunak eta egiaztatu prozesadoreak formatua onartzen duela berriro saiatu aurretik.

{{< capture src="/en/guides/0.9/img/knowledge-ingest.png" alt="field-course.txt fitxategia, simple_ingest prozesadorearekin." caption="Instalazio bakoitzak bere prozesadoreak ditu." >}}

## 3. Bilatu esaldia {#query}

Ireki **Kontsulta**, idatzi «ur-laginak» eta sakatu **Bidali kontsulta**. Egiaztatu fitxategiaren izena eta lau orduko araua. Antzekotasun-puntuazio altuak bakarrik ez du esaten pasarteak galderari erantzuten dion.

{{< capture src="/en/guides/0.9/img/knowledge-query.png" alt="Kontsultak field-course.txt fitxategiko lau orduko araua itzuli du." caption="Hemen berreskuratutako testua ikusten duzu, ereduak erantzun aurretik." >}}

## 4. Erabili laguntzaile batean {#attach}

[Sortu tutorea](/eu/guides/0.9/first-assistant/). Gorde aurretik, hautatu **Simple Rag** eta markatu `field_course`. Egiaztatu txantiloiak `{context}` duela pasarteetarako eta `{user_input}` galderarako. Dagoeneko **No Rag** aukerarekin gorde baduzu, sortu beste laguntzaile bat. Ezin da prozesadorea aldatu editatzean.
