---
title: "Configura la primera organització"
description: "Entra a l’administració del lloc, assigna el centre a una persona responsable i acorda amb el campus com obrir LAMB des del curs."
translationKey: v09-first-administration
weight: 170
needs: "Una [instal·lació operativa](/ca/guides/0.9/installation/) i les credencials d’administració de la primera arrencada."
result: "El centre té una persona responsable i l’equip del campus sap quina eina de curs ha de registrar."
---

La primera tasca com a **administrador del sistema** és decidir qui gestionarà cada centre. En aquest exemple creem Campus Nord i l’assignem a la Marta. Si ja té responsable, envia-li [la guia de l’organització](/ca/guides/0.9/org-settings/).

## 1. Entra amb el compte d'administració del lloc {#sign-in}

Obre l'adreça pública del LAMB. Entra al Creator amb el correu i la contrasenya que es van configurar a la primera arrencada a `LAMB_ADMIN_EMAIL` i `LAMB_ADMIN_PASSWORD`. Si no veus **Administració**, comprova amb quin compte hi has entrat abans de donar d'alta ningú.

L'organització del sistema ja existeix. Una organització aplega les persones que comparteixen la configuració dels models i l'administració. Per fer una prova petita amb un únic criteri d'accés pots fer servir la del sistema amb comptes ordinaris de docent. Si el Campus Nord té administració, normes d'accés o pressupost per a models propis, crea una organització per al centre. Hi caben tants cursos com calgui.

## 2. Nomena l'administradora del centre {#school}

1. A **Administració → Gestió d'Usuaris → Crear Usuari**, crea un compte ordinari del Creator a l'organització del sistema per a qui gestionarà el centre. En l'exemple és la Marta. Si ja té aquest compte, omet el pas.
2. A **Administració → Organitzacions → Crear Organització**, escriu Campus Nord i un identificador únic, per exemple `science-ca`. Fes servir minúscules, xifres i guionets.
3. Tria la Marta. Quan desis, el seu compte **es traslladarà** al Campus Nord i ella en serà l'administradora. Qui administra el lloc s'ha de quedar a l'organització del sistema. Si deixes el camp buit, més endavant podràs donar aquesta funció a algú de la llista de membres del centre.
4. Deixa el registre desactivat durant la prova. Copia la configuració del sistema només si el centre té permís per fer servir aquells proveïdors **i les seves credencials**. La còpia es fa un sol cop. Desa l’organització.

{{< capture src="/ca/guides/0.9/img/first-school.png" alt="Formulari del Campus Nord amb la Marta seleccionada, el registre desactivat i la còpia activada." caption="Fes servir un compte diferent per administrar el centre." details="#screenshots" >}}

## 3. Delega la configuració del model {#model}

Facilita a la Marta l’adreça de Creator, el nom de l’organització i les dades del proveïdor autoritzat per un canal segur. Demana-li que [triï i comprovi el model per defecte](/ca/guides/0.9/org-settings/#models) amb el seu compte. Anota qui respon del consum i quines dades es poden enviar.

## 4. Connecta l'eina d'activitats {#activity}

**LTI** és l’estàndard que utilitza el campus per obrir LAMB des d’un curs i indicar el rol de la persona. Acordeu la versió amb l’administració del campus. Segueix només les instruccions d’aquella versió.

Per a **LTI 1.1**, torna al compte d'administració del lloc. A **Administració → Configuració LTI**, configura i desa la clau de consumidor i el secret compartit.

Fes arribar l'URL de llançament, la clau i el secret original a qui administra el campus virtual per un canal segur. Introdueix els mateixos valors a l'eina externa del campus. Els asteriscs de la pantalla no serveixen de secret.

{{< capture src="/ca/guides/0.9/img/first-activity-tool.png" alt="URL de llançament, clau d'exemple i secret ocult." caption="L'URL ha de fer servir l'adreça HTTPS pública del lloc i acabar en /lamb/v1/lti/launch. L'adreça i la clau de la imatge són d'una prova local." details="#screenshots" >}}

Consulta [els camps del Moodle](/ca/guides/0.9/moodle/). L'eina del curs, l'enllaç al Creator del centre i la publicació d'un sol assistent tenen dades d'accés diferents.

Per a **LTI 1.3**, segueix [el procediment de registre del campus](/ca/releases/0.9/#lti-13). La clau i el secret anteriors només serveixen per a la 1.1.

## 5. Dona accés al professorat {#teachers}

Acorda amb qui administra el centre quines vies oferireu. Aquesta persona gestiona les altes a l’organització. L’equip del campus registra les eines externes.

- **Contrasenya.** Crea el compte al Campus Nord o habilita el registre per a aquesta organització i fes arribar la clau de registre al docent en privat. Fes servir de 8 a 64 caràcters entre lletres de la a a la z sense accents, xifres, guionets i guions baixos. Comença i acaba amb una lletra o una xifra.
- **Des del curs.** Dona al docent un [codi de creador](/ca/guides/0.9/creator-codes/) del Campus Nord. L'introduirà quan l'hi demani l'activitat. És diferent de la clau de registre.
- **Enllaç propi del Creator.** Als paràmetres del centre, configura LTI Creator amb una clau i un secret propis. Registra una altra eina externa per al professorat amb les dades de llançament del Creator del centre (`/lamb/v1/lti_creator/launch`). Deixa aquest enllaç fora de les activitats de l'alumnat.

## 6. Abans de la primera classe {#check}

Confirma que l’eina externa estigui disponible en un curs de prova i obri LAMB. Organitza una [prova d’accés amb l’administració del centre](/ca/guides/0.9/organization-check/#verify) amb comptes diferents de docent i estudiant. Si veuen els mateixos controls, verifica els rols que envia el campus i l’[adreça registrada](/ca/guides/0.9/lti/#routes).

## Sobre les captures {#screenshots}

Captures del 16 de desembre de 2026 amb la versió preliminar del LAMB 0.9 amb xat natiu ([`d6c85bdf`](https://github.com/Lamb-Project/lamb/commit/d6c85bdf54a0f55811dae7ba26eebc3315758cd5)). Els comptes i les credencials són ficticis. En versions anteriors els controls poden variar.
