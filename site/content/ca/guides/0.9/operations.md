---
title: "Investiga errors, consum i actualitzacions"
description: "Localitza l’origen d’una resposta fallida, interpreta la quota d’un curs i assaja un canvi de versió."
translationKey: v09-operations
weight: 200
needs: "Un servei en marxa, l’organització afectada i l’hora local d’una petició de prova."
result: "Pots localitzar el servei que ha atès la petició i repetir-la després d’un canvi sense exposar dades del curs a l’informe."
---

## Identifica el servei que ha fallat {#log}

Al tauler de l’organització, desplega **Registre de serveis**. Busca l’hora de la incidència tenint en compte els fusos horaris. El registre agrupa errors semblants d’una mateixa hora i compta les incidències de 30 dies. Actualitzar torna a consultar l’historial. Per comprovar la recuperació, repeteix una prova innòcua.

{{< capture src="/ca/guides/0.9/img/service-log.png" alt="Registre de serveis amb dos errors del model agrupats en una entrada." caption="Comprova el nombre d’incidències a més del nombre de files." >}}

- **Recuperació**. Consulta la col·lecció directament. Si retorna el fragment, revisa la base i el processador de recuperació de l’assistent.
- **Model**. Revisa disponibilitat, credencials i límits de peticions. L’administrador del lloc pot comparar organitzacions a **Admin**. [Referència del registre](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/organization-service-log.md).

## Interpreta l’informe d’accés a models {#usage}

A **Settings → LLM access**, prem **Refresh usage**. Compara les quotes compromeses amb els tokens consumits. Desplega el curs i l’activitat i descarrega el CSV per model. Pot faltar el detall de tokens pendents. Un cost absent és desconegut encara que consti el total de tokens. Les estimacions fan servir tarifes actuals i ometen descomptes i altres càrrecs del proveïdor.

## Comprova l’actualització en una còpia {#upgrade}

[Restaura una còpia en un entorn aïllat](/ca/guides/0.9/installation/#upgrade). Desactiva els enviaments a serveis reals. Compara un docent, un estudiant, una activitat anterior, una conversa, un adjunt i una avaluació a totes dues versions. Resol les pèrdues de registres o permisos i verifica que pots restaurar la versió anterior abans de programar el canvi.
