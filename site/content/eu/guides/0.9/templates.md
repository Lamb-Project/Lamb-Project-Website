---
title: "Berrerabili txantiloiak eta jarraibideak"
description: "Eman tutore batzuei irakasteko modu bera eta egiaztatu bakoitzak zer jasotzen duen."
translationKey: v09-templates
weight: 120
---

## Idatzi bi eremuak {#placeholders}

Ireki **Prompt Txantiloiak → Txantiloi Berria** eta jarri «Landa-tutorea» izena. **Sistemaren mezuak** tutorearen zeregina zehazten du. Probatu jarraibide hau.

> Eskatu ikasleari kalkulua azaltzeko. Materialean daturen bat falta bada, adierazi zein.

Dokumentuak erabiltzen dituen tutorearentzat, idatzi bi lerro hauek **mezuaren txantiloian**. Mantendu giltzak. Hemen txertatzen ditu LAMBek berreskuratutako pasarteak eta galdera. Errubrika baterako, mantendu prozesadoreak proposatutako formatua.

```text
Ikastaroko materiala {context}
Ikaslearen galdera {user_input}
```

## Gehitu paragrafo bat {#instruction}

Ireki **Gehitu jarraibide bat**, berrikusi **Azaldu iturriak zeure hitzekin** eta sakatu **Gehitu sistemaren mezuari**. Editatu paragrafo berria eta gorde. Gehitu duzun hizkuntzan geratuko da.

{{< capture src="/en/guides/0.9/img/writing-instruction.png" alt="Parafraseatzeko jarraibidearen aurrebista sistemaren mezuaren azpian." caption="Aurrebista irakur dezakezu zirriborroa aldatu gabe." >}}

## Aplikatu eta probatu {#reuse}

[Laguntzailearen editorean](/eu/guides/0.9/first-assistant/#create), gorde zirriborroko testua lehenik. **Kargatu Txantiloia** aukerak bi eremuak kopiatzen ditu formulariora. Hautatu ezagutza-basea bereiz. Gorde eta [probatu materialak erantzuten ez duen galdera bat](/eu/guides/0.9/testing/#questions). Errepikatu proba testua erabiltzen duen laguntzaile bakoitzarekin.
