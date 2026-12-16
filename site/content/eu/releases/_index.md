---
title: Bertsio-oharrak
description: Zer aldatu den LAMB bertsio bakoitzean, zergatik aldatu den eta instalazio batek zer egin behar duen horren aurrean.
translationKey: releases
weight: 9
---

Orri hauek jasotzen dute LAMB bertsio bakoitzak zer gehitzen eta aldatzen duen, aldaketa bakoitzaren arrazoia eta administratzaile batek zer egin behar duen bertsioa berritzean. Kodearekin alderatuta idatzita daude: sarrera bakoitzak adierazten du zein arazo publikotan (issue) edo iturburu-kodeko zein lekutan egiazta daitekeen.

| Bertsioa | Egoera 2026ko abenduaren 16an | Oharrak |
|---|---|---|
| **0.9** | Aurrebista `dev` adarrean, `d6c85bdf` berrikuspena. | [Txat integratua, taldeak, ohar-koadernoak, LTI 1.3 eta ebaluazioa](/eu/releases/0.9/) |
| **0.8** | `v0.8` gisa etiketatua 2026ko azaroaren 11n. | [LAMB 0.8 bertsioaren berritasunak](/eu/releases/0.8/): ikastaroko jarduerak modulu gisa, fitxategien ebaluazioa, LLM sarbidea. [Iturburu-kodea etiketa horretan](https://github.com/Lamb-Project/lamb/tree/v0.8) |
| **0.7** | `v0.7` gisa etiketatua 2026ko urriaren 20an. | [LAMB 0.7 bertsioaren berritasunak](/eu/releases/0.7/): LAMB LEGATUS, Moodle konexioa, laguntza-sarbidea, sortzaileen API gakoak. [Iturburu-kodea etiketa horretan](https://github.com/Lamb-Project/lamb/tree/v0.7) |

## 0.7 bertsiotik bazatoz {#coming-from-07}

0.7 bertsiotik 0.9 bertsiora igarotzen den instalazio batek 0.8 eta 0.9 bertsioetako aldaketak batera jasotzen ditu, 0.9 bertsioa 0.8 bertsioaren gainean eraikita dagoelako. Irakurri bi orriak. Laburpena:

- **0.9 bertsioan txata LAMBen dabil.** Irakurri [bihurketa-prozedura](/eu/guides/0.9/installation/#upgrade) zerbitzu zaharra ordezkatu aurretik.
- Erakundearen arabera, [ikastaroko jardueren](/eu/guides/0.9/publishing/) artean txata, gainbegiratutako ebaluazioa, ereduetarako sarbidea eta taldeko RAG tailerra egon daitezke.
- **Lehenik, leheneratu babeskopia ingurune isolatu batean.** Egiaztatu sarbidea, elkarrizketen historia, fitxategiak eta notak kopian.
- **Portaera bat aldatzen da abian diren elkarrizketetan.** 0.9 bertsiotik aurrera, elkarrizketa batek hasi zeneko sistemaren prompta gordetzen du. Ikusi [Bertsio-berritzeko oharrak](/eu/releases/0.9/#upgrade-notes) eguna aukeratu aurretik.
- **Administrazioa.** Egiaztatu [LTI erregistroa](/eu/guides/0.9/lti/), [Creator kodeak](/eu/guides/0.9/creator-codes/) eta aukerako zerbitzuak, hala nola [ereduetarako sarbidea](/eu/guides/0.9/llm-access/).

## Nola irakurri egoera {#status}

**Hautagai-bertsio** bat probatzen ari den bertsio bat da. Proiektuaren garapen-instantzian exekutatzen da, eta etiketatu aurretik oraindik alda daiteke. Bertsio **etiketatu** bat da instalazioek erabiltzea espero den bertsioa. LAMB Creatorren goiko ezkerreko izkinako etiketak erakusten du instalazio batek zein bertsio exekutatzen duen, eta irakasle batek ikusten duena erakundeak gaitu duenaren araberakoa ere bada. Ikusi [Bertsioak eta funtzioen erabilgarritasuna](/eu/availability/).

Aukeratu [0.8ko](/eu/guides/0.8/) edo [0.9 aurrebistako](/eu/guides/0.9/) gida irudidunak.
