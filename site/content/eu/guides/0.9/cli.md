---
title: "Erabili Creator komando-lerrotik"
description: "Identifikatu kredentzial egokiak eta kontsultatu baliabideak aldatu gabe."
translationKey: v09-cli
weight: 220
needs: "Terminala, LAMB helbidea eta pasahitza duen Creator kontua."
result: "Komando-lerroak erabiltzaile egokia identifikatu eta Creatorren laguntzaile berak erakusten ditu."
---

## Aukeratu sarbide egokia {#choose}

- Zure laguntzaileak terminaletik kontsultatzeko, erabili LAMB CLI pasahitz bidezko saioa onartzen duen Creator kontu batekin. Ikastarotik soilik sar bazaitezke, jarraitu Creator-en edo galdetu administratzaileari kontu-aukerei buruz.
- Aplikazio batek argitaratutako laguntzaile bat erabiltzeko, erabili [API gako mugatu bat](/eu/guides/0.9/learning-tool/#key).

## Instalatu bertsio hau {#install}

[Dagokion iturburu-kodearen kopiatik](https://github.com/Lamb-Project/lamb/tree/d6c85bdf54a0f55811dae7ba26eebc3315758cd5), Python 3.10 edo berriagoa eta `uv` erabilita macOS edo Linuxen, exekutatu komando hauek terminalean. Lehendik dagoen instalazioa erabil dezakezu tokiko zerbitzaririk abiarazi gabe.

```sh
cd lamb-cli
uv venv .venv
source .venv/bin/activate
uv pip install --python .venv/bin/python -e .
lamb --help
```

## Egiaztatu zerbitzaria eta kontua {#check}

Ordeztu adibideko helbidea LAMBen egiaztatutako helbidearekin. Idatzi pasahitza eskatzean soilik. `whoami` ondoren, gelditu identitatea zuzena ez bada. Alderatu izen bat eta identifikatzaile bat Creator-ekoekin. Zerrendatzeko komando hauek ez dituzte irakaskuntza-baliabideak aldatzen.

```sh
lamb login --server-url https://lamb.example.edu
lamb whoami
lamb assistant list
lamb kb list
lamb template list
lamb logout
```

Begiratu [bertsio honen CLI erreferentzia](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/lamb-cli/README.md) aldaketak automatizatu aurretik. Gorde kredentzialak eta saio-fitxategiak partekatutako biltegietatik kanpo.
