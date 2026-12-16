---
title: "Tria models, permisos i límits"
description: "Comprova quin servei rep cada tasca i què controla l’organització."
translationKey: v09-org-settings
weight: 260
---

## Identifica el model de cada petició {#models}

Obre l’organització correcta a **Org Admin → Settings → API**. Primer [comprova una connexió](/ca/guides/0.9/first-administration/#model). Anota quins materials estan autoritzats per a cada destinació.

- **Assistent o avaluador.** Defineix un model predeterminat i, si convé, un de ràpid. Si falta el ràpid o es desactiva el model específic, la petició següent pot anar al predeterminat. Comprova que pugui rebre els mateixos documents, inclosos els PDF d’avaluació.
- **LAMB LEGATUS.** Revisa el proveïdor i el model propis i després el model de traducció opcional. Prem **Desa la configuració de LAMB LEGATUS**. Comprova també quin servei explica les aprovacions. El contingut del curs pot conservar noms i identificadors.
- **Multimèdia i fonts.** Revisa per separat l’[extracció d’imatges](/ca/guides/0.9/managing-knowledge/#images), la transcripció i la indexació. Encara que el xat sigui local, aquests serveis poden funcionar en un altre lloc.

## Habilita les funcions necessàries {#tools}

A **Settings → General**, revisa els equips i els complements d’importació permesos a les biblioteques. Prova-ho amb un compte docent ordinari. A [Moodle](/ca/guides/0.9/moodle/#connector), comença per la lectura. Revisa a part els permisos de publicació i qualificació. Per a l’[accés a models](/ca/guides/0.9/llm-access/#teacher), fixa una quota de prova i verifica els models permesos.

## Comprova un límit de publicació {#limits}

A **Quotes de publicació**, compara el límit de l’organització amb el nombre d’assistents publicats pel docent i qualsevol excepció individual. Abans de canviar-lo, comprova quins es fan servir en cursos. Retirar un recurs actiu pot interrompre una classe. La quota compta assistents. El [consum de tokens](/ca/guides/0.9/operations/#usage) té controls propis.
