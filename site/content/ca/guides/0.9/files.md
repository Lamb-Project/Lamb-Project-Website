---
title: "Dona un fitxer a un segon assistent"
description: "Dona al tutor una norma del laboratori, compara les respostes i comprova quin text s’envia."
translationKey: v09-files
weight: 30
needs: "El [primer assistent](/ca/guides/0.9/first-assistant/). Baixa el fitxer d’exemple d’aquesta pàgina."
result: "Pots distingir quin assistent té la norma i justificar amb el fitxer el termini de les 14:00."
---

## Llegeix el fitxer d’exemple {#choose}

Tot el fitxer cap en una frase. Indica el termini de lliurament i no diu quant costa un kit de recanvi. Preguntarem per totes dues coses.

{{< course-note label="Baixa field-course.txt" >}}
Les mostres d’aigua han d’arribar al laboratori en un màxim de quatre hores.
{{< /course-note >}}

Aquest cop LAMB enviarà la **nota sencera** al model amb la pregunta. L’alumnat podrà llegir el que citi l’assistent. Fes servir només material que puguis compartir amb la classe i amb el servei del model.

## Crea Field_tutor {#attach}

L’opció que decideix quines fonts es faran servir queda blocada en desar per primer cop. Conserva `Field_coach` per comparar. Prem **Crear Assistent**, posa-li el nom `Field_tutor`, escriu «Planifica la recollida d’una mostra.» com a descripció i mantén **Model per defecte**. Substitueix el prompt del sistema.

> Pregunta’m a quina hora he recollit la mostra d’aigua. Fes servir la norma adjunta per ajudar-me a calcular el termini. Si al fitxer hi falta una dada, digues-ho.

1. A **Processador RAG**, tria **Single File Rag**. El RAG és la tècnica d’aportar material de referència per respondre una pregunta. Aquí la referència és el teu fitxer.
2. A **Pujar Nou Arxiu**, tria `field-course.txt`. Comprova que el cercle al costat del nom quedi marcat.
3. A **Plantilla de Prompt**, posa primer el fitxer i després el missatge de l’estudiant. Copia aquestes línies i desa.

```text
{context}

{user_input}
```

{{< capture src="/ca/guides/0.9/img/teacher-file.png" alt="Single File Rag amb field-course.txt seleccionat a Field_tutor." caption="La referència forma part de l’assistent. Cada xat nou amb aquest tutor la pot fer servir." >}}

## Fes la mateixa pregunta als dos assistents {#compare}

En un xat nou amb cada assistent, fes aquesta pregunta.

> He recollit la mostra a les 10. Fins a quina hora la puc lliurar?

`Field_coach` hauria de demanar la norma del laboratori. `Field_tutor` pot sumar quatre hores a les 10 i explicar per què el termini acaba **a les 14:00**. Si et sembla que ho ha encertat per casualitat, demana-li que citi la norma. Compara la citació amb el fitxer.

{{< capture src="/ca/guides/0.9/img/teacher-answer.png" alt="Xat amb Field_tutor i resposta sobre el termini." caption="Aquesta resposta de prova prové d’un simulador local. Per tornar a començar, prem New a Chat History." >}}

## Comprova el fitxer o canvia’l {#manage}

Si la resposta falla, obre l’assistent desat i comprova el nom del fitxer i els dos marcadors. Per a un document llarg, més endavant podràs [cercar fragments rellevants](/ca/guides/0.9/knowledge/).

{{% details title="Si fas servir un PDF o un altre fitxer" closed="true" %}}

Puja un PDF amb text seleccionable o tria una referència existent. També s’admeten TXT, Markdown, JSON i DOCX. Aplica reconeixement de text als escanejos. Si hi ha un diagrama, descriu-lo o fes servir una imatge amb un model amb visió.

Obre **Fonts de Coneixement → Els meus fitxers**. Cerca pel nom i prem **Visualitza**. En un PDF comprova el text extret. **Baixa** recupera l’original. La previsualització pot ser més curta que el fitxer.

{{< capture src="/en/guides/0.9/img/reference-preview.png" alt="Text extret d’un PDF breu a Els meus fitxers." caption="L’exemple només conté «Study trees.». Comprova les equacions, les xifres i les unitats del teu fitxer." >}}

Per canviar un PDF o una imatge, puja’n un altre amb un nom diferent, selecciona’l a l’assistent i repeteix la prova. Conserva l’anterior fins que canviïs totes les referències. L’eliminació és definitiva i pot trencar enllaços.

Els [límits de la referència](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/single-file-sources.md#limits) són 100.000 caràcters extrets o 25 megapíxels. L’organització i el model poden imposar límits inferiors.

{{% /details %}}
