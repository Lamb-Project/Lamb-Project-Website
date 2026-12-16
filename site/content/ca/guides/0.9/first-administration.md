---
title: "Configura la primera organització"
description: "Entra a l'administració del lloc, tria qui gestionarà el centre, connecta un model i prova un curs amb dos comptes diferents."
translationKey: v09-first-administration
weight: 160
---

**Avanç del LAMB 0.9 · Administració del lloc i del centre.** Després de la instal·lació, segueix l'exemple del Campus Nord amb un curs de prova. Si fas servir la [0.8, consulta'n la guia](/ca/guides/0.8/first-administration/).

## 1. Entra amb el compte d'administració del lloc {#sign-in}

Obre l'adreça pública del LAMB. Entra al Creator amb el correu i la contrasenya que es van configurar a la primera arrencada a `LAMB_ADMIN_EMAIL` i `LAMB_ADMIN_PASSWORD`. Si no veus **Administració**, comprova amb quin compte hi has entrat abans de donar d'alta ningú.

L'organització del sistema ja existeix. Una organització aplega les persones que comparteixen la configuració dels models i l'administració. Per fer una prova petita amb un únic criteri d'accés pots fer servir la del sistema amb comptes ordinaris de docent. Si el Campus Nord té administració, normes d'accés o pressupost per a models propis, crea una organització per al centre. Hi caben tants cursos com calgui.

## 2. Nomena l'administradora del centre {#school}

1. A **Administració → Gestió d'Usuaris → Crear Usuari**, crea un compte ordinari del Creator a l'organització del sistema per a qui gestionarà el centre. En l'exemple és la Marta. Si ja té aquest compte, omet el pas.
2. A **Administració → Organitzacions → Crear Organització**, escriu Campus Nord i un identificador únic, per exemple `science-ca`. Fes servir minúscules, xifres i guionets.
3. Tria la Marta. Quan desis, el seu compte **es traslladarà** al Campus Nord i ella en serà l'administradora. Qui administra el lloc s'ha de quedar a l'organització del sistema. Si deixes el camp buit, més endavant podràs donar aquesta funció a algú de la llista de membres del centre.
4. Deixa el registre desactivat durant la prova. Copia la configuració del sistema només si el centre té permís per fer servir aquells proveïdors **i les seves credencials**. La còpia es fa un sol cop. Desa els canvis, tanca la sessió i entra com a Marta.

{{< capture src="/ca/guides/0.9/img/first-school.png" alt="Formulari del Campus Nord amb la Marta seleccionada, el registre desactivat i la còpia activada." caption="Fes servir un compte diferent per administrar el centre." details="#screenshots" >}}

## 3. Comprova un model {#model}

Entra a **Admin Org → Settings → API**. Revisa el proveïdor autoritzat, l'adreça del servidor i les credencials. Si el centre encara no té connexió, configura-la amb qui administra el lloc. Comprova la connexió i habilita almenys un model a **Manage Models**. Si la llista és buida, comprova que el LAMB pugui arribar al proveïdor i llegir-ne la llista de models.

A **Model per defecte global**, tria el proveïdor i després un dels models habilitats. Prem **Commit Changes**, torna-hi a entrar i comprova la selecció. L'organització farà servir aquest model quan no se'n demani cap altre.

{{< capture src="/ca/guides/0.9/img/first-model.png" alt="Els camps de proveïdor i model mostren openai i gpt-4o." caption="Són valors d'un simulador local. Tria un proveïdor autoritzat per als materials que s'hi enviaran." details="#screenshots" >}}

Prova les opcions de [model predeterminat i ràpid](/ca/guides/0.9/first-assistant/#model). Si es desactiva un model concret, l’assistent pot recórrer al predeterminat de l’organització. Comprova que tingui autorització per processar el mateix material, inclosos els PDF lliurats. Revisa per separat els [models de LEGATUS i de traducció](/ca/guides/0.9/legatus/#data) abans d’activar l’accés a Moodle.

## 4. Connecta l'eina d'activitats {#activity}

Per a **LTI 1.1**, torna al compte d'administració del lloc. A **Administració → Configuració LTI**, configura i desa la clau de consumidor i el secret compartit.

Fes arribar l'URL de llançament, la clau i el secret original a qui administra el campus virtual per un canal segur. Introdueix els mateixos valors a l'eina externa del campus. Els asteriscs de la pantalla no serveixen de secret.

{{< capture src="/ca/guides/0.9/img/first-activity-tool.png" alt="URL de llançament, clau d'exemple i secret ocult." caption="L'URL ha de fer servir l'adreça HTTPS pública del lloc i acabar en /lamb/v1/lti/launch. L'adreça i la clau de la imatge són d'una prova local." details="#screenshots" >}}

Consulta [els camps del Moodle](/ca/guides/0.9/moodle/). L'eina del curs, l'enllaç al Creator del centre i la publicació d'un sol assistent tenen dades d'accés diferents.

Per a **LTI 1.3**, segueix [el procediment de registre del campus](/ca/releases/0.9/#lti-13). La clau i el secret anteriors només serveixen per a la 1.1.

## 5. Dona accés al professorat {#teachers}

- **Contrasenya.** Crea el compte al Campus Nord o habilita el registre per a aquesta organització i fes arribar la clau de registre al docent en privat. Fes servir de 8 a 64 caràcters entre lletres de la a a la z sense accents, xifres, guionets i guions baixos. Comença i acaba amb una lletra o una xifra.
- **Des del curs.** Dona al docent un [codi de creador](/ca/guides/0.9/creator-codes/) del Campus Nord. L'introduirà quan l'hi demani l'activitat. És diferent de la clau de registre.
- **Enllaç propi del Creator.** Als paràmetres del centre, configura LTI Creator amb una clau i un secret propis. Registra una altra eina externa per al professorat amb les dades de llançament del Creator del centre (`/lamb/v1/lti_creator/launch`). Deixa aquest enllaç fora de les activitats de l'alumnat.

## 6. Abans de la primera classe {#check}

1. Amb un compte ordinari de docent, comprova l'organització, [crea un assistent](/ca/guides/0.9/first-assistant/), fes una pregunta sense dades sensibles i publica'l.
2. En un curs de prova, afegeix l'eina externa d'activitats. Obre-la com a docent, configura un xat amb l'assistent i desa els canvis.
3. Entra des del campus amb un altre compte d'estudiant. Comprova el nom de l'activitat, llegeix els avisos i fes una pregunta. Confirma que arriba la resposta i que no hi ha controls de docent. Si s'obre el Creator, revisa [quina eina has registrat](/ca/guides/0.9/lti/).

## Sobre les captures {#screenshots}

Captures del 16 de desembre de 2026 amb la versió preliminar del LAMB 0.9 amb xat natiu ([`d6c85bdf`](https://github.com/Lamb-Project/lamb/commit/d6c85bdf54a0f55811dae7ba26eebc3315758cd5)). Els comptes i les credencials són ficticis. En versions anteriors els controls poden variar.
