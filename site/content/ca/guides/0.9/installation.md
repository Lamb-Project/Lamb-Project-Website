---
title: "Instal·la la 0.9 o assaja una actualització"
description: "Executa la versió amb xat natiu en una instal·lació neta o verifica la migració en una còpia restaurada abans de canviar el servei."
translationKey: v09-installation
weight: 160
needs: "Un servidor que administres i un entorn a part per fer proves. Si LAMB ja està en servei, parteix d’una còpia verificada."
result: "L’script de verificació confirma la revisió esperada. Pots obrir la pàgina d’accés i recuperar el servei original si cal."
---

Aquesta guia correspon a la [versió candidata 0.9 a `d6c85bdf`](https://github.com/Lamb-Project/lamb/tree/d6c85bdf54a0f55811dae7ba26eebc3315758cd5). Creator, el xat de l’alumnat i Avaluació supervisada comparteixen una adreça pública. No cal un servei independent d’Open WebUI. **Si ja tens LAMB, comença per [assajar l’actualització](#upgrade).**

Cal comprovar tres interfícies. El professorat prepara assistents a **Creator**. L’alumnat entra des del curs al **xat** o a una avaluació. La base de coneixement (KB) cerca fragments per als assistents. La biblioteca desa els materials.

## Instal·lació local nova {#fresh}

Necessites Python 3.9 o posterior, Git, Bash i Docker Compose V2. En un directori buit amb un projecte de Compose nou, executa aquestes ordres. Tria un proveïdor autoritzat o ajorna la tria. La configuració crea `.env` a l’arrel. Protegeix-lo i desa’n una còpia.

```sh
git clone https://github.com/Lamb-Project/lamb.git lamb-09-pilot
cd lamb-09-pilot
git checkout --detach d6c85bdf54a0f55811dae7ba26eebc3315758cd5
bash scripts/setup.sh
bash scripts/deploy-native.sh --expected-revision "$(git rev-parse HEAD)"
bash scripts/verify-deployment.sh --expected-revision "$(git rev-parse HEAD)"
```

Obre l’adreça configurada (per defecte `http://localhost:9099`). Comprova la revisió, les tres aplicacions web i els serveis de coneixement i biblioteca. Per a classe, segueix les [instruccions d’HTTPS i servidor intermediari](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/installation/native-09.md#https) amb un nom de servidor accessible des del campus i els navegadors. Verifica-ho amb el mateix projecte, entorn i fitxers de configuració.

## Assaja l’actualització {#upgrade}

1. Llegeix el [procediment de còpia, conversió i restauració](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/native-student-chat-upgrade.md). Anota la revisió, configuració, volums, registres i recomptes. Atura les escriptures per obtenir una còpia coherent dels dos magatzems i dels fitxers pujats. Conserva el servei anterior i les claus per poder tornar enrere.
2. Verifica i restaura la còpia en un entorn aïllat. Conserva l’adreça de l’administrador i configura `LAMB_ADMIN_EMAIL`, `LAMB_ADMIN_NAME` i `LAMB_ADMIN_PASSWORD`. Engega la versió nova sobre la còpia, verifica-la i atura l’escriptura abans d’importar. Executa primer la previsualització del conversor de xats. Revisa cada registre pendent i cada correspondència.
3. Compara transcripcions, adjunts, permisos, lliuraments i notes. Prova els enllaços existents amb comptes de docents i estudiants que ja els feien servir. Assaja la restauració. Repeteix les comprovacions en el canvi definitiu i conserva a part els canvis posteriors si tornes enrere.

[Configura la primera organització](/ca/guides/0.9/first-administration/) · [Tria l’enllaç del campus](/ca/guides/0.9/lti/) · [Guia de la 0.8](/ca/guides/0.8/installation/)
