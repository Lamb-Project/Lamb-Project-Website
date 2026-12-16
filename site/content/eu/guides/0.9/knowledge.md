---
title: "Bilatu pasarteak ezagutza-base batean"
description: "Igo ohar bat, berreskuratu esaldi bat eta lotu ezagutza-basea laguntzaile berri bati."
translationKey: v09-knowledge
weight: 230
needs: "Ohar labur bat, indexatzeko baimena eta [fitxategi bakarreko laguntzaileekin](/eu/guides/0.9/files/) esperientzia."
result: "Bilaketak araua eta fitxategiaren izena itzultzen ditu. Tutore berriak beste elkarrizketa batean erabil dezake."
---

[Fitxategi bakarreko tutoreak](/eu/guides/0.9/files/) ohar osoa irakurtzen du. Testu luzeetarako, **ezagutza-basea** LAMBek araka dezakeen bilduma bat da. Dokumentuak pasartetan banatu eta hautatutako pasarteak bidaltzen ditu galderarekin batera. Berreskurapen bidezko sorkuntza areagotuaren (RAG) adibide bat da.

## 1. Prestatu iturri bat {#note}

Gorde esaldi hau `field-course.txt` izeneko testu arrunteko fitxategi batean. Ez idatzi ordezko tresneriaren prezioa. [Bigarren proba](/eu/guides/0.9/testing/) egiteko balioko dizu.

> Ur laginak lau orduko epean iritsi behar dira laborategira.

## 2. Sortu eta bete ezagutza-basea {#ingest}

1. Ireki **Ezagutza Iturriak → Ezagutza Baseak → Ezagutza Basea Sortu**. Eman `Field course` izena, gehitu deskribapena eta berretsi. Adibidean `field_course` izenarekin gorde da.
2. Ireki eta hautatu **Gehitu edukia**. Aukeratu fitxategia eta testurako prozesadore bat, adibidez `simple_ingest`. Sakatu **Igo fitxategia** behin.
3. **Fitxategiak** atalean, itxaron prozesua amaitu arte. Huts egiten badu, begiratu lanaren xehetasunak eta egiaztatu prozesadoreak formatua onartzen duela berriro saiatu aurretik.

{{< capture src="/en/guides/0.9/img/knowledge-ingest.png" alt="field-course.txt fitxategia, simple_ingest prozesadorearekin." caption="Instalazio bakoitzak bere prozesadoreak ditu." >}}

## 3. Bilatu esaldia {#query}

Ireki **Kontsulta**, idatzi «ur-laginak» eta sakatu **Bidali kontsulta**. Egiaztatu fitxategiaren izena eta lau orduko araua. Antzekotasun-puntuazio altuak bakarrik ez du esaten pasarteak galderari erantzuten dion.

{{< capture src="/en/guides/0.9/img/knowledge-query.png" alt="Kontsultak field-course.txt fitxategiko lau orduko araua itzuli du." caption="Hemen berreskuratutako testua ikusten duzu, ereduak erantzun aurretik." >}}

## 4. Erabili laguntzaile batean {#attach}

Sortu beste laguntzaile bat, adibidez `Field_library`. Berrerabili [tutorearen jarraibideak](/eu/guides/0.9/files/#attach). Gorde aurretik, hautatu **Simple Rag** eta markatu `field_course`. Mantendu `{context}` pasarteetarako eta `{user_input}` galderarako. [Errepikatu probak](/eu/guides/0.9/testing/#questions) eta alderatu erantzunak.

{{< capture src="/eu/guides/0.9/img/assistant-field.png" alt="Field_tutor deskribapenarekin, jarraibideekin eta eredu lehenetsiarekin." caption="Simple Rag hautatuta dago eta field_course laukia markatuta dago." >}}
