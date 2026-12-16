---
title: "Comprova la teva organització i tria el model"
description: "Entra amb el compte que t’ha donat l’administrador del sistema. Comprova un model abans de convidar docents."
translationKey: v09-org-settings
weight: 130
needs: "L’adreça d’una instal·lació de LAMB en funcionament i un compte d’administració de l’organització. Demana’ls a qui gestiona LAMB."
result: "Torna a obrir la configuració. Continua seleccionat el model autoritzat i saps quins materials docents pot rebre."
---

## Entra al centre correcte {#open}

Obre l’adreça de LAMB que t’ha donat la institució. Entra a **Creator**, l’espai on el professorat prepara assistents. Mira el nom que figura sota el teu. Aquesta és l’**organització** de la qual gestiones el professorat, les eines i el consum. A l’exemple és Campus Nord. Si el nom no coincideix o no veus **Admin Org**, comprova el compte amb l’administrador del sistema abans de canviar res.

## Defineix el model per defecte {#models}

El model és el servei que genera respostes. Esbrina quin servei autoritza la institució per al material que enviaran docents i estudiants.

Entra a **Admin Org → Settings → API**. Revisa el proveïdor autoritzat, l'adreça del servidor i les credencials. Si el centre encara no té connexió, configura-la amb qui administra el lloc. Comprova la connexió i habilita almenys un model a **Manage Models**. Si la llista és buida, comprova que el LAMB pugui arribar al proveïdor i llegir-ne la llista de models.

A **Model per defecte global**, tria el proveïdor i després un dels models habilitats. Prem **Commit Changes**, torna-hi a entrar i comprova la selecció. L'organització farà servir aquest model quan no se'n demani cap altre.

{{< capture src="/ca/guides/0.9/img/first-model.png" alt="Els camps de proveïdor i model mostren openai i gpt-4o." caption="Són valors d'un simulador local. Tria un proveïdor autoritzat per als materials que s'hi enviaran." >}}

## Abans d’activar altres serveis {#services}

- **Assistent o avaluador.** Defineix un model predeterminat i, si convé, un de ràpid. Si falta el ràpid o es desactiva el model específic, la petició següent pot anar al predeterminat. Comprova que pugui rebre els mateixos documents, inclosos els PDF d’avaluació.
- **LAMB LEGATUS.** Revisa el proveïdor i el model propis i després el model de traducció opcional. Prem **Desa la configuració de LAMB LEGATUS**. Comprova també quin servei explica les aprovacions. El contingut del curs pot conservar noms i identificadors.
- **Multimèdia i fonts.** Revisa per separat l’extracció d’imatges, la transcripció i la indexació. Encara que el xat sigui local, aquests serveis poden funcionar en un altre lloc.

## Habilita les funcions necessàries {#tools}

Comença per les eines que requereix la prova. A **Settings → General**, comprova si el professorat pot crear equips i quines importacions de biblioteca hi ha disponibles. Aclareix quins materials es poden compartir. Deixa l’accés opcional a dades de Moodle i les claus de models per a estudiants per a proves separades. L’enllaç normal del curs funciona de manera independent.

## Comprova un límit de publicació {#limits}

A **Quotes de publicació**, compara el límit de l’organització amb el nombre d’assistents publicats pel docent i qualsevol excepció individual. Abans de canviar-lo, comprova quins es fan servir en cursos. Retirar un recurs actiu pot interrompre una classe. La quota compta assistents. El consum de tokens té controls propis.
