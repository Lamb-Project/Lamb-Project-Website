---
title: Notes de versió
description: Què ha canviat a cada versió de LAMB, per què ha canviat i què hi ha de fer una instal·lació.
translationKey: releases
weight: 9
---

Aquestes pàgines recullen què afegeix i què canvia cada versió de LAMB, el motiu de cada canvi i què ha de fer un administrador quan actualitza. S’han escrit contrastant-les amb el codi: cada entrada indica la incidència pública o el lloc del codi font on es pot comprovar.

| Versió | Estat el 16 de desembre de 2026 | Notes |
|---|---|---|
| **0.9** | Versió preliminar a `dev`, revisió `d6c85bdf`. | [Xat integrat, equips, blocs de notes, LTI 1.3 i avaluació](/ca/releases/0.9/) |
| **0.8** | Etiquetada com a `v0.8` l’11 de novembre de 2026. | [Novetats de LAMB 0.8](/ca/releases/0.8/): les activitats de curs com a mòduls, avaluació de fitxers, LLM access. [Codi font a l’etiqueta](https://github.com/Lamb-Project/lamb/tree/v0.8) |
| **0.7** | Etiquetada com a `v0.7` el 20 d’octubre de 2026. | [Novetats de LAMB 0.7](/ca/releases/0.7/): LAMB LEGATUS, la connexió amb Moodle, accés de suport, claus d’API de creador. [Codi font a l’etiqueta](https://github.com/Lamb-Project/lamb/tree/v0.7) |

## Si vens de la 0.7 {#coming-from-07}

Una instal·lació que passa de la 0.7 a la 0.9 rep alhora els canvis de la 0.8 i els de la 0.9, perquè la 0.9 es construeix sobre la 0.8. Llegeix totes dues pàgines. En resum:

- **A la 0.9 el xat s’executa a LAMB.** Revisa el [procediment de conversió](/ca/guides/0.9/installation/#upgrade) abans de substituir el servei anterior.
- Segons la institució, les [activitats del curs](/ca/guides/0.9/publishing/) poden incloure xat, avaluació supervisada, accés a models i un taller de RAG en equip.
- **Restaura primer una còpia en un entorn aïllat.** Comprova els accessos, l’historial de converses, els fitxers i les notes a la còpia.
- **Canvia un comportament per a les converses en curs.** A partir de la 0.9, una conversa conserva el prompt del sistema amb què va començar. Consulta les [notes d’actualització](/ca/releases/0.9/#upgrade-notes) abans de triar el dia.
- **Administració.** Comprova el [registre LTI](/ca/guides/0.9/lti/), els [codis de Creator](/ca/guides/0.9/creator-codes/) i els serveis opcionals com l’[accés a models](/ca/guides/0.9/llm-access/).

## Com s’ha de llegir l’estat {#status}

Una **versió candidata** és una versió en proves. Funciona a la instància de desenvolupament del projecte i encara pot canviar abans que s’etiqueti. Una versió **etiquetada** és la que s’espera que facin servir les instal·lacions. L’etiqueta de la cantonada superior esquerra de LAMB Creator mostra la versió que fa servir una instal·lació, i el que veu un docent també depèn del que hagi habilitat l’organització. Consulta [Versions i disponibilitat de les funcionalitats](/ca/availability/).

Tria les guies il·lustrades de la [0.8](/ca/guides/0.8/) o de la [versió preliminar 0.9](/ca/guides/0.9/).
