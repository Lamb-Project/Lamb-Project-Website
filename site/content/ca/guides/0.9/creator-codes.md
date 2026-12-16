---
title: "Crea un codi de Creator per al professorat"
description: "Gestiona l’accés docent des del curs, limita els usos i redacta el missatge d’ajuda."
translationKey: v09-creator-codes
weight: 140
needs: "La [configuració de l’organització](/ca/guides/0.9/org-settings/) i la confirmació que el professorat pot obrir una activitat de LAMB al campus."
result: "Tens un codi actiu desat en privat, pots consultar-ne els usos i saps què llegirà un docent sense codi."
---

Un **codi de Creator** permet al professorat incorporar-se a l’organització quan entra per primer cop des d’un curs. Cada persona rep un compte propi. Un codi actiu pot servir per a diversos docents.

**Ets docent?** Ves directament a [on has d’introduir el codi](/ca/guides/0.9/start-here/#enter-the-code).

## Abans de començar {#before-you-start}

- Confirma amb el suport del campus que LAMB estigui disponible com a activitat al curs de prova. La plataforma del campus (LMS) identifica el docent quan obre l’activitat.
- Els codis són d’una **organització**. L’organització del sistema també pot tenir codis, cosa que serveix a una instal·lació que no en té cap altra. Un compte creat amb un dels seus codis és un usuari normal, no un administrador.
- Els administradors necessiten el rol d’administrador en aquella organització. Els docents necessiten el rol de professor al curs de l’LMS.

Un codi només serveix a una persona que l’LMS presenta com a docent, i només a la pàgina que LAMB retorna quan aquella persona obre una activitat. Un estudiant no el pot fer servir, i ningú no el pot fer servir des de fora de l’LMS. Dins d’aquests límits, qualsevol docent que tingui el codi pot entrar a la teva organització mentre el codi sigui actiu: fes servir la data de caducitat, el límit d’usos i el botó **Desactiva** per mantenir-ne el control.

## Crea un codi {#create-a-code}

1. Inicia la sessió a LAMB Creator i obre **Admin Org → Settings → LTI Creator**. Baixa fins a **Codis de creador**.
2. A **Codi nou**, escriu una **Etiqueta**, per exemple el quadrimestre o la facultat. L’etiqueta és per a tu: els docents no la veuen. Afegeix-hi una **Data de caducitat**, un **Límit d’usos**, totes dues coses o cap.

   {{< capture src="/en/guides/0.9/img/codes-form.png" alt="Formulari de codi de Creator amb l’etiqueta Field course i un límit de 30 usos." caption="Cada docent obté el seu compte. Tornar a entrar no consumeix cap altre ús." >}}

3. Prem **Crea el codi**. LAMB mostra el codi una sola vegada: tres grups de quatre caràcters. Prem **Copia**, passa’l als teus docents i després prem **Ja l’he desat**.
4. A partir d’aquell moment, la llista mostra els quatre últims caràcters del codi, l’estat, quants docents l’han fet servir i quan caduca. LAMB no conserva el codi, de manera que no el pot tornar a mostrar. Si es perd un codi, crea’n un altre.

   {{< capture src="/images/guides/0.9/creator-codes-admin-list.png" alt="La llista de codis de creador: Summer school 2027, desactivat, 0 de 10 usos; Autumn term 2026, actiu, 1 de 30 usos; un avís diu que el primer s’ha desactivat; a sota, el text de l’organització" caption="Un docent ha fet servir el codi de tardor. El d’estiu està desactivat fins que faci falta. Dades de demostració." details="#screenshots" >}}

**Desactiva** atura un codi a l’instant i **Activa** el recupera. Desactivar un codi no afecta els comptes que ja s’hi han creat. Un codi amb la data passada apareix com a **Caducat**; un que ha arribat al límit, com a **Esgotat**.

## Escriu el missatge que veurà el professorat {#write-the-text}

Un docent que arriba sense compte, i potser sense codi, ha de saber a qui demanar-lo. A la mateixa pantalla, **Text per als docents sense compte** conté aquest missatge: escriu-lo a **Text d’aquesta organització** i prem **Desa el text**. **Restaura el text predeterminat** torna al text per defecte. Inclou-hi un contacte. Qualsevol persona que arribi a aquesta pantalla el podrà llegir. No hi posis el codi.

On apareix el text depèn de com estigui connectat l’LMS:

- **Amb LTI 1.1**, LAMB no coneix l’organització del docent fins que s’introdueix el codi, de manera que la pàgina mostra el **text predeterminat de la instal·lació**. L’escriu l’administrador del sistema en aquesta mateixa pantalla, a l’organització del sistema. El text de la teva organització apareix sota el missatge quan es rebutja un dels teus codis perquè està desactivat, caducat o esgotat.
- **Amb LTI 1.3**, quan el registre de l’LMS està habilitat per a una sola organització, la pàgina mostra des del principi el text d’aquella organització.

## Què has d’enviar al professorat {#enter-the-code}

Envia en privat el codi, el nom del curs, el títol de l’activitat, la data de caducitat i [les instruccions per entrar com a docent](/ca/guides/0.9/start-here/#enter-the-code). Qui ja tingui compte pot arribar directament a la configuració. Per comprovar l’accés, pregunta quina organització apareix sota el seu nom a Creator.

## Si el codi es rebutja {#if-refused}

Pregunta quin missatge surt. L’última columna indica què pots respondre. Evita demanar captures on es vegi el codi.

{{< capture src="/images/guides/0.9/creator-codes-teacher-refused.png" alt="La mateixa pàgina amb un missatge en vermell: That code is not valid. Check it and try again. El camp Creator code és buit i a punt per a un altre intent" caption="Un codi que no existeix. Dades de demostració." details="#screenshots" >}}

| Missatge | Què vol dir | Què cal fer |
|---|---|---|
| That code is not valid. Check it and try again. | No hi ha cap codi així en aquest LAMB. | Revisa els caràcters. Els codis no contenen mai 0, O, 1 ni I. |
| This code is no longer active. | Un administrador l’ha desactivat. | Demana un codi vigent. El text de l’organització, sota el missatge, diu a qui. |
| This code has expired. | La data ha passat. | Demana un codi vigent. |
| This code has reached its limit of uses. | L’han fet servir tants docents com permetia. | Demana un codi vigent. |
| Too many attempts. Wait a few minutes, then open the activity from your LMS again. | Cinc intents rebutjats en quinze minuts. | Espera quinze minuts i torna a obrir l’activitat. |
| You already have an account in this organization. Go back and choose it. | El codi és d’una organització de la qual ja formes part. | Torna enrere i tria aquella organització. |
| An account for this LMS user already exists in this organization, obtained from another LMS. Ask your LAMB administrator. | Algú amb el mateix número d’usuari en un altre LMS té aquest compte. | Pregunta al teu administrador. |
| This code belongs to an organization that your LMS is not connected to. | Amb LTI 1.3, el codi ha de ser d’una organització habilitada per al teu LMS. | Pregunta al teu administrador. |
| Your LAMB account in this organization is disabled. | Un administrador ha desactivat el teu compte. | Pregunta al teu administrador. |
| Session expired. | La pàgina ha estat oberta més de quinze minuts. | Torna a obrir l’activitat des de l’LMS. |

## Més d’una organització {#several-organizations}

Cada organització gestiona els seus codis. Si algú treballa en un altre centre, envia-li [les instruccions per afegir una segona organització](/ca/guides/0.9/start-here/#several-organizations). Comprova l’organització seleccionada abans de desar l’activitat. La tria queda fixada per a aquella activitat.

## Si el docent perd l’enllaç de tornada {#activity-and-creator}

La barra de tornada dura fins a quatre hores des que s’obre l’activitat. La pàgina de configuració caduca al cap de dues hores. El docent que ja té compte pot [tornar a obrir l’activitat](/ca/guides/0.9/start-here/#returning) sense cap altre codi. Si li apareix una altra activitat, pregunta-li quina pestanya ha fet servir.

## Comprova un compte existent {#identity}

LAMB fa servir la identitat del campus per accedir des del curs. Un canvi de correu no crea un compte nou. Qui ja hagi fet servir l’enllaç de Creator per a docents pot tenir un compte vinculat al campus i saltar-se la pantalla del codi.

## El que un codi no fa {#limits}

- No converteix ningú en administrador. Un administrador del sistema pot promoure un compte després.
- No dona cap contrasenya. Un compte que entra a LAMB amb un correu i una contrasenya és un compte a part: es fa servir a la pàgina d’inici de sessió de LAMB i no intervé en les activitats que s’obren des de l’LMS, encara que el seu correu sigui el que envia l’LMS.
- No és la clau de registre de l’organització, que pertany al formulari de registre de la pàgina d’inici de sessió de LAMB. Cadascuna es rebutja al lloc de l’altra.
- L’enllaç específic de Creator obre l’espai docent. Les invitacions d’equip i els codis de classe donen accés a un equip.

## Sobre les captures {#screenshots}

El formulari Field course es va capturar el 16 de desembre a `d6c85bdf`. Dos docents de prova van fer servir el mateix codi i van obtenir comptes diferents. Les altres imatges mostren la versió preliminar del 15 de novembre. Algunes etiquetes han canviat. Les dades són fictícies.
