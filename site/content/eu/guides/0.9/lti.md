---
title: "Aukeratu ikastarorako esteka egokia"
description: "Erregistratu ikastaroko jarduera, irakasleentzako Creator sarbidea edo argitaratutako laguntzaile bat LTI 1.1 edo 1.3 bidez."
translationKey: v09-lti
weight: 180
needs: "HTTPS helbide publikoa, [konfiguratutako erakundea](/eu/guides/0.9/first-administration/) eta campusean tresnak erregistra ditzakeen norbait."
result: "Badakizu zer helburu, protokolo eta erakunde hautatu diren eta espero den pantaila ikusten duzu proba-ikastarotik."
---

**Learning Tools Interoperability (LTI)** estandarraren bidez Moodle bezalako plataformek LAMB ireki dezakete pertsonaren ikastaroko rola adierazita. Ikastaro berri baterako erabili **ikastaroko jarduera**. Irakasleak konfigurazioa edo panela ikusiko du. Ikasleak agindutako jarduera ikusiko du.

## Zer orri ireki behar da? {#routes}

| Helmuga | LTI 1.1 abiarazteko bidea | LTI 1.3 parametro pertsonalizatuak |
|---|---|---|
| Ikastaroko jarduera | `/lamb/v1/lti/launch` | Utzi `lamb_tool` ezarri gabe |
| Creator | `/lamb/v1/lti_creator/launch` | `lamb_tool=creator` + `organization=<slug>` |
| Argitaratutako laguntzaile bat | `/lamb/v1/lti_users/lti` | `lamb_tool=assistant` + `assistant=<argitalpen-gakoa>` |

**1.1** bertsioan, erabili dagokion errenkadako gakoa eta sekretua. Jardueraren ezarpen orokorretatik, erakundeko Creator konfiguraziotik eta banakako argitalpenetik datoz, hurrenez hurren. Mugatu Creator esteka irakasleei. Zuzeneko argitalpena ikastaroko txat berriaren oharrik gabe ireki daiteke. Azaldu ikasleei nork duen sarbidea bide hori erabili aurretik.

**1.3** bertsioan, hirurek beheko saioa hasteko eta abiarazteko helbide berak erabiltzen dituzte. Sartu parametro bakoitza bere aldetik ikaskuntza-plataforman. Ordeztu erakundearen identifikatzaile laburra edo argitalpen-gakoa. Ez idatzi sekreturik edo kontuaren kredentzialik eremu horietan.

## Erregistratu LTI 1.3 eskuz {#register}

1. Sistemaren administratzailearen LTI ezarpenetan kopiatu HTTPS helbide publikoak, saioa hastekoa (`/lamb/v1/lti/login`), abiarazteko eta birbideratzekoa (`/lamb/v1/lti/launch`) eta gako publikoena (`/lamb/v1/lti/jwks`).
2. Sortu kanpoko tresna plataforman eta sartu helbide horiek. Kalifikazioak itzultzeko, gaitu kalifikazio-zerbitzua eta eman jarduerari kalifikazio-zutabe bat.
3. Erregistratu LAMBen plataformaren jaulkitzailea, bezeroaren eta inplementazioaren IDak eta baimenaren, tokenaren eta gako multzoaren helbideak. Aukeratu baimendutako erakundeak eta kalifikazioen helmugak. Probatu bi konturekin [Moodlen](/eu/guides/0.9/moodle/) edo zure plataforman.

[Erregistro-pantailak](/eu/releases/0.9/#lti-13) · [Erreferentzia teknikoa](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/architecture/lti_landscape.md)
