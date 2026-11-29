---
title: "Dona a cada conversa els seus propis valors amb els filtres del prompt"
description: "Escriu marcadors com {{RANDOM:25-70}} a les instruccions d’un assistent perquè cada conversa rebi els seus propis números: un altre client, un altre pressupost o un altre exercici per a cada estudiant, fix durant tota la conversa."
translationKey: v09-prompt-filters
weight: 2
---

**Per a docents.** Un filtre del prompt omple valors a les instruccions d’un assistent quan comença una conversa. Amb el filtre que inclou LAMB 0.9, escrius `{{RANDOM:25-70}}` al prompt del sistema i cada conversa nova rep el seu propi nombre enter entre 25 i 70. El nombre es manté durant tota aquella conversa.

Les captures són reals, de la versió candidata 0.9, amb una organització i un docent inventats. Mostren la interfície en anglès; els noms d’aquesta guia són els de la interfície en català. [Sobre les captures](#screenshots).

## Per a què serveix {#uses}

- **Un joc de rol amb un cas diferent cada vegada.** Els estudiants entrevisten un client: a un li toca una fleca amb 4 treballadors i 46.000 euros; al següent, 11 treballadors i 30.000 euros.
- **Un exercici amb dades diferents per a cada estudiant.** El mateix problema amb altres dades, perquè no puguin copiar una sola resposta.
- **Un cas pràctic amb un altre punt de partida.** Un pressupost, un termini o una mida de població, sortejats dins dels límits que triïs.

## Abans de començar {#before-you-start}

- La teva institució fa servir **LAMB 0.9**.
- Pots editar l’assistent a LAMB Creator. El filtre és al **Mode Avançat** del formulari de l’assistent.

## Afegeix un filtre del prompt {#add}

1. Obre l’assistent i la seva pestanya **Editar**, o **Crear Assistent** per a un de nou. Activa **Mode Avançat**. A la dreta apareix el tauler **Filtres del prompt**.
2. A **Prompt del Sistema**, escriu un marcador allà on vagi cada valor: `{{RANDOM:mínim-màxim}}`. Per exemple:

   ```text
   You play the owner of a small bakery who wants a web shop. Students interview you
   to find out what you need. Stay in role and answer only what you are asked.

   Your facts for this conversation: you have {{RANDOM:3-12}} employees, a budget of
   {{RANDOM:25-70}} thousand euros, and you need the shop running in {{RANDOM:2-9}} months.
   Do not say that these values were assigned to you.
   ```

3. A **Filtres del prompt**, tria **Afegeix enters aleatoris**. El filtre apareix a la llista com a **1. Enters aleatoris**, marcat.
4. Tria **Mostra un exemple**. El tauler mostra les instruccions amb un sorteig possible. La previsualització no canvia res: les instruccions que vas escriure i les converses reals queden igual.
5. Desa l’assistent (**Desar Canvis**, o el botó de creació si és nou).

{{< capture src="/images/guides/0.9/prompt-filters-editor.png" alt="Editor de l’assistent en Advanced Mode: el prompt del sistema d’un joc de rol amb la propietària d’una fleca, amb tres marcadors RANDOM, i a la dreta el tauler Prompt filters amb un filtre Random integers i una mostra en què els marcadors van passar a 4, 46 i 8" caption="La propietària de la fleca a qui cal entrevistar. La mostra de la dreta és un sorteig possible. LAMB 0.9, dades inventades." >}}

{{< capture src="/images/guides/0.9/prompt-filters-panel.png" alt="El tauler Prompt filters sol: l’explicació, la sintaxi del marcador, el filtre Random integers marcat amb Move up, Move down i Remove, els botons Add random integers i Preview sample, i el text de mostra" caption="El tauler Prompt filters. La mostra no es desa enlloc." >}}

## Les regles {#rules}

- **El marcador va al prompt del sistema.** Un marcador a la plantilla del prompt, o al prompt del sistema d’un assistent sense el filtre, arriba al model tal com està escrit.
- **Només nombres enters.** Els dos límits hi són inclosos, poden ser negatius i es poden escriure en qualsevol ordre: `{{RANDOM:70-25}}` funciona igual que `{{RANDOM:25-70}}`.
- **Cada marcador sorteja el seu propi nombre.** Dos marcadors amb els mateixos límits poden donar dos nombres diferents. No hi ha manera de repetir un valor sortejat en dos llocs.
- **Els valors es sortegen quan comença la conversa i no canvien durant la conversa.** LAMB desa les instruccions amb els seus valors per a aquella conversa i les fa servir a cada missatge.
- **Una conversa nova torna a sortejar,** també per al mateix estudiant.
- **L’assistent pot dir els valors si l’hi demanen.** Vénen d’una font aleatòria segura, de manera que ningú no els pot predir, però no són secrets. Indica a l’assistent a les instruccions com els ha de tractar, com fa l’exemple amb la seva darrera frase.
- **Un canvi s’aplica a les converses que comencen després.** Una conversa ja en curs conserva les instruccions amb què va començar.
- **Límits.** Com a màxim 100 marcadors, instruccions de fins a 100.000 caràcters i límits entre menys i més un bilió. Un marcador que LAMB no pot llegir impedeix desar, amb el missatge "Invalid random marker. Use {{RANDOM:minimum-maximum}} with integer bounds."

## Comprova-ho abans que el facin servir els estudiants {#check}

1. Prem **Mostra un exemple** unes quantes vegades: cada sorteig ha de donar un cas que acceptaries.
2. A la pestanya **Xat** de l’assistent, comença dues converses noves i pregunta pels valors: han de ser diferents entre les dues converses i mantenir-se dins de cadascuna.
3. A **Tests**, cada execució de prova sorteja els seus propis valors. Escriu respostes esperades que valguin per a qualsevol valor de l’interval, per exemple "fa servir el pressupost que se li va donar i no el canvia durant l’entrevista" en lloc d’un nombre.

## Amb LAMB LEGATUS o la línia d’ordres {#legatus-cli}

- **LAMB LEGATUS:** demana-li, per exemple: "Activa els valors aleatoris a client_interview". Proposa el canvi i espera la teva aprovació. "Desactiva els valors aleatoris" funciona igual.
- **Línia d’ordres:** `lamb assistant create` i `lamb assistant update` accepten `--random-filter` per activar el filtre i `--no-random-filter` per desactivar-lo, i `lamb assistant preview-filters` mostra un sorteig possible, com **Mostra un exemple**:

  ```text
  lamb assistant update 42 --system-prompt 'Client age: {{RANDOM:25-70}}' --random-filter
  lamb assistant update 42 --no-random-filter
  lamb assistant preview-filters 42
  ```

## El que encara no fa {#limits}

- **Els nombres enters aleatoris són l’únic filtre** a la 0.9. La llista està pensada per admetre altres tipus més endavant.
- **No pots veure quins valors li van tocar a un estudiant.** Cap pantalla no mostra els valors d’una conversa.
- **Dues opcions del xat dels estudiants han d’estar desactivades.** Els xats temporals i un prompt del sistema personal definit per l’estudiant acaben en un error amb els assistents. El teu administrador desactiva els dos permisos a l’administració del xat dels estudiants ([notes de la versió](/ca/releases/0.9/#upgrade-notes)).
- **Els programes que criden directament LAMB** han de conservar la conversa, o les instruccions ja fixades, d’un missatge al següent ([notes de la versió](/ca/releases/0.9/#prompt-lifecycle)).

**Resultat esperat:** el teu assistent dona a cada conversa nova els seus propis valors, els valors es mantenen dins d’una conversa i has comprovat que cada sorteig dona un cas acceptable.

## Sobre les captures {#screenshots}

Les imatges són captures reals de LAMB 0.9 (etiqueta de versió `v0.9-dev.1`), fetes el 29 de novembre de 2026 en un desplegament de prova amb la branca de desenvolupament. L’organització, el docent i l’assistent són inventats. La captura no va enviar res a cap model.
