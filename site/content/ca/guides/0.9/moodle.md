---
title: "Connecta LAMB i Moodle"
description: "Configura l’enllaç del curs i decideix per separat si el professorat pot fer servir dades de Moodle amb LEGATUS."
translationKey: v09-moodle
weight: 190
needs: "Accés d’administració a Moodle i les [dades de registre LTI](/ca/guides/0.9/lti/) acordades amb qui administra LAMB."
result: "Tots dos rols arriben a la pantalla correcta. Saps quins permisos addicionals calen per a les notes o les dades del curs."
---

Si el campus fa servir una altra plataforma, [passa a la comprovació de serveis](/ca/guides/0.9/operations/).

Per al curs fes servir l’eina externa estàndard de Moodle. El connector opcional permet a LEGATUS accedir al compte de Moodle del docent. Una activitat LTI funciona sense connector. Cap de les dues vies requereix instal·lar cap connector propi a Moodle.

## 1. Registra l’eina externa {#activity}

A l’administració del lloc de Moodle, cerca **Eina externa → Gestiona les eines** i configura una eina manualment. Posa-hi un nom clar, com ara «Activitat de curs LAMB», i fes-la disponible al curs pilot.

- **LTI 1.3.** Segueix el [registre a totes dues plataformes](/ca/guides/0.9/lti/#register). A Moodle, fes servir l’URL del conjunt de claus públiques. Copia a LAMB les dades de la plataforma Moodle, inclòs l’identificador de desplegament.
- **LTI 1.1.** Introdueix l’URL públic acabat en `/lamb/v1/lti/launch` i la [clau global de consumidor amb el secret original](/ca/guides/0.9/first-administration/#activity). El valor emmascarat no serveix de secret.

## 2. Prova dues vegades el mateix enllaç {#check}

1. Fes servir un compte docent de prova. Afegeix l’eina LAMB registrada a un curs de proves, obre-la i configura un xat.
2. Amb un altre compte matriculat com a estudiant, obre l’enllaç, llegeix l’avís i entra-hi. Si Moodle incrusta l’eina, obre el xat a la pestanya que t’ofereix. Envia una pregunta, surt i torna a obrir la mateixa activitat de Moodle. Cerca la conversa.

{{< capture src="/en/guides/0.9/img/moodle-entry.png" alt="Moodle mostra l’avís de LAMB a l’activitat Classroom." caption="Comprovat amb un compte d’estudiant diferent a Moodle 4.5." >}}

## Comprova el retorn de notes {#grade-return}

A Avaluació supervisada, activa les qualificacions de l’activitat de Moodle i permet que l’eina les retorni. LTI 1.3 necessita el servei de qualificacions i la columna corresponent. LTI 1.1 fa servir Outcomes. Fes un lliurament de prova i revisa el qualificador quan el docent publiqui la nota.

## Opcional · Connecta un compte docent de Moodle {#connector}

**Administració.** Autoritza primer els models i serveis que poden rebre continguts del curs, inclosos els noms. Configura la [clau de xifratge específica i el servei mòbil de Moodle](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/installation/moodle-connector.md). Habilita el connector a l’organització amb l’adreça HTTPS exacta de Moodle. Comença en mode de només lectura. Publicar als fòrums i canviar notes requereix permisos específics i aprovació.

Demana a un docent de prova que [connecti el seu compte](/ca/guides/0.9/moodle-tasks/#connect) i verifiqui la llista de cursos. No demanis el seu testimoni ni el QR d’accés.
