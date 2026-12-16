---
title: "Prepara una rúbrica per a una avaluació supervisada"
description: "Defineix dos criteris, comprova una nota a mà i vincula la rúbrica a l'assistent que revisarà el PDF."
translationKey: v09-rubrics
weight: 350
needs: "Un enunciat i exemples de treballs que mereixin notes diferents."
result: "Pots calcular una nota d’exemple a mà i explicar quant hi aporta cada criteri."
---

**Avanç del LAMB 0.9 · Professorat.** En aquest exercici l'alumnat executa un tokenitzador i lliura l'ordre, el resultat i una explicació del recompte de tokens. Un informe que només mostra el resultat es mereix una part dels punts. Decideix quants abans de configurar l'assistent.

## 1. Descriu què hi esperes trobar {#create}

1. Al Creator, obre **Fonts de Coneixement → Rúbriques → Crear Rúbrica**. Escriu el títol `Tokenizer_Lab`, una descripció breu, l'assignatura i el nivell educatiu.
2. Tria **Punts** i fixa la **Puntuació Màxima** en **2**. Farem servir tres nivells per criteri, del 0 al 2. L'activitat mostrarà la nota global sobre 10.
3. Escriu el primer criteri, Evidències, amb un pes de **60**. Afegeix-hi una descripció. Per a cada nivell indica els punts, l'etiqueta i què ha de constar al lliurament. Fes servir **Afegir Nivell** o treu la fila que sobra amb la creu fins que tinguis tres nivells.

{{< capture src="/ca/guides/0.9/img/rubric-create.png" alt="Criteri d'evidències amb un pes de 60 i nivells editables de 2, 1 i 0 punts." caption="El nivell més baix val zero. Descriu-lo també." details="#screenshots" >}}

4. Prem **Afegir Criteri**, escriu Explicació i assigna-li un pes de **40**. Fes servir les mateixes etiquetes i puntuacions. Comprova que els pesos sumin el **100 %**, desa la rúbrica i torna-la a obrir a **Les Meves Rúbriques**.

| Criteri | Complet (2) | Parcial (1) | Absent (0) |
|---|---|---|---|
| Evidències · 60 % | Ordre i resultat | Només el resultat | Sense resultat |
| Explicació · 40 % | Justifica el recompte amb un exemple | Descriu el recompte | No l'explica |

{{< capture src="/ca/guides/0.9/img/rubric-example.png" alt="Taula desada amb un 60 % per a les evidències i un 40 % per a l'explicació." caption="Llegeix cada fila. Dos docents podrien distingir un nivell del següent?" details="#screenshots" >}}

## 2. Comprova la nota a mà {#score}

Una estudiant lliura un PDF que només diu `Output: 2`. Obté **1 de 2** en evidències i **0 de 2** en explicació. Sobre deu, `10 × (0,60 × 1/2 + 0,40 × 0/2) = 3`. Una resposta completa podria mostrar `tokenize "fish!"`, el resultat `2` i explicar que aquest tokenitzador compta el signe d'exclamació com un token a part.

Fes servir el **3/10** per contrastar la proposta. El model interpreta la rúbrica i proposa una nota. Et correspon comprovar tant les evidències com el càlcul.

## 3. Edita la rúbrica o conserva'n una altra versió {#edit}

Obre una rúbrica teva, prem **Edita** i fes clic en una cel·la. Prem Retorn en un camp curt o Ctrl+Retorn (⌘+Retorn al Mac) en una descripció. Esc cancel·la el canvi de la cel·la. Abans de desar pots fer servir **Desfés** i **Refés**. Corregeix els camps marcats i tria **Actualitza la rúbrica**. Per conservar l'original per a un altre curs tria **Desa com a rúbrica nova** i posa-hi un altre títol.

## 4. Tria-la en crear un assistent {#select}

1. Crea un assistent, per exemple `tokenizer_lab`. Tria un model autoritzat per la teva institució. A **Mode Avançat → Processador RAG**, selecciona **Rubric Rag** (`rubric_rag`) quan el creïs. Si el processador d'un assistent existent està blocat, crea'n un de nou.
2. A **Selecciona una rúbrica**, cerca `Tokenizer_Lab` i marca'n la fila. Comprova el títol seleccionat. Fes servir **Markdown** per a una taula o JSON per a dades estructurades. Deixa la plantilla fixa `{user_input}` tal com està.

{{< capture src="/ca/guides/0.9/img/rubric-selection.png" alt="Tokenizer_Lab seleccionada a l'assistent amb el format Markdown." caption="La cerca filtra les opcions. Marca el botó de la fila per triar la rúbrica." details="#screenshots" >}}

3. Escriu la tasca i la regla per a la manca d'evidències a les instruccions del sistema. Per exemple, «Avalua un informe sobre un tokenitzador. Ha d'incloure l'ordre, el resultat i una explicació del recompte. Si hi falta el resultat, posa un zero a evidències. Comenta cada criteri i dona una nota sobre deu».
4. Desa els canvis, torna a obrir l'assistent i comprova la rúbrica. Prova'l amb la resposta breu anterior, una de completa i una que no tingui res a veure amb l'exercici. Revisa l'explicació i la nota de cadascuna.
5. [Publica l'assistent](/ca/guides/0.9/publishing/). Si un altre docent configurarà el curs, comparteix-hi l'assistent d'acord amb les normes de l'organització. Comprova que el pot seleccionar des de l'activitat.

Continua amb [Avaluació supervisada](/ca/guides/0.9/supervised-assessment/) per lliurar el PDF d'exemple, revisar la proposta i enviar una nota al Moodle.

## Sobre les captures {#screenshots}

Captures del 16 de desembre de 2026 amb la versió preliminar del LAMB 0.9 amb xat natiu ([`d6c85bdf`](https://github.com/Lamb-Project/lamb/commit/d6c85bdf54a0f55811dae7ba26eebc3315758cd5)). El material de l'exercici és fictici i s'ha mantingut en anglès a les captures. El model de la demostració és un simulador local.
