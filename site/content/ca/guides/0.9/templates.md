---
title: "Reutilitza plantilles i instruccions"
description: "Dona a diversos tutors el mateix enfocament didàctic i comprova què rep cadascun."
translationKey: v09-templates
weight: 270
needs: "Una instrucció que vulguis reutilitzar i un [assistent que puguis editar](/ca/guides/0.9/first-assistant/)."
result: "Pots carregar la plantilla en un altre esborrany i localitzar on s’inseriran la pregunta i les fonts."
---

## Redacta els dos camps {#placeholders}

Obre **Plantilles de Prompt → Nova Plantilla** i anomena-la «Tutor de camp». El **missatge de sistema** defineix la tasca del tutor. Prova aquesta instrucció.

> Demana a l’estudiant que expliqui el càlcul. Si falta una dada al material, indica quina.

Per a un tutor documental, posa aquestes dues línies a la **plantilla del missatge**. Conserva les claus. Aquí LAMB insereix els fragments recuperats i la pregunta. Per a una rúbrica, conserva el format que suggereix el processador.

```text
Material del curs {context}
Pregunta de l’estudiant {user_input}
```

## Afegeix un paràgraf {#instruction}

Obre **Afegeix una instrucció**, revisa **Parafraseja les fonts** i prem **Afegeix al missatge de sistema**. Edita el paràgraf nou i desa. Conserva la llengua en què l’has afegit.

{{< capture src="/en/guides/0.9/img/writing-instruction.png" alt="Previsualització de la instrucció per parafrasejar sota el missatge de sistema." caption="Pots llegir la previsualització sense modificar l’esborrany." >}}

## Aplica i prova {#reuse}

A l’[editor de l’assistent](/ca/guides/0.9/first-assistant/#create), guarda primer el text de l’esborrany. **Carregar Plantilla** copia els dos camps al formulari. Selecciona a part la base de coneixement. Desa i [prova una pregunta sense resposta al material](/ca/guides/0.9/testing/#questions). Repeteix la comprovació a cada assistent que faci servir el text.
