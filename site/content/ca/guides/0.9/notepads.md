---
title: "Assigna un exercici del bloc de notes a cada xat"
description: "Tria un cas complet per títol, posició o sorteig i comprova quina pàgina ha fet servir l’assistent."
translationKey: v09-notepads
weight: 290
needs: "Diversos casos pràctics i un assistent on puguis [inserir un filtre](/ca/guides/0.9/prompt-filters/)."
result: "Pots identificar la pàgina triada i confirmar que l’assistent fa servir tot el cas."
---

Una [base de coneixement](/ca/guides/0.9/knowledge/) cerca fragments relacionats amb una pregunta. El bloc de notes incorpora una pàgina completa al missatge de sistema a l’inici de la conversa. Fes-lo servir per mantenir el mateix cas durant tot l’exercici.

## Escriu dues pàgines {#write}

A **Fonts de Coneixement → Blocs de notes**, tria **Bloc de notes nou**. Posa-hi `Equilibrium`. Escriu un títol diferent i un exercici breu a cada pàgina. Fes servir **Afegeix una pàgina** i després **Desa el bloc de notes**.

{{< capture src="/ca/guides/0.9/img/notepad-editor.png" alt="Exercici d’equilibri amb les pàgines Balance i Heat." caption="Fes servir material de pràctica que puguis divulgar. El model rep la pàgina i la pot repetir." >}}

## Tria una pàgina a l’assistent {#draw}

1. Edita l’assistent. A **Mode Avançat**, obre [els filtres](/ca/guides/0.9/prompt-filters/) i tria **Afegeix una pàgina del bloc de notes**. Selecciona el bloc i dona-li un nom curt com ara `lab`.
2. Tria per títol per mantenir `Heat` encara que canviï l’ordre, per número per a una posició fixa o per sorteig per a un interval. Insereix el marcador a les instruccions de sistema.
3. Prem **Mostra un exemple** i revisa el text. Desa i inicia una conversa nova. El tauler de l’activitat mostra el nom curt, el número, el títol i la revisió de la pàgina.

{{< capture src="/ca/guides/0.9/img/notepad-draw.png" alt="El sorteig inclou des de la pàgina u, Balance, fins a la dos, Heat." caption="La previsualització no fixa el sorteig següent d’un estudiant." >}}

## Si canvia el bloc {#changes}

Un xat nou permet un altre sorteig i pot repetir pàgina. Fes-lo servir per practicar. Per mantenir una assignació fixa per estudiant cal un altre mètode. Les converses noves fan servir la darrera revisió desada. Comprova els enllaços si canvies títols, reordenes pàgines o deixes de compartir el bloc. Les converses obertes conserven el text inicial. [Edició i permisos](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/notepads.md#editing-and-sharing).
