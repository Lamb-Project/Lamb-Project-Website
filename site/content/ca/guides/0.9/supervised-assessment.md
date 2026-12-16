---
title: "Organitza una avaluació supervisada"
description: "Recull un PDF des del curs, revisa la nota i els comentaris de l'assistent i envia la qualificació del docent al Moodle."
translationKey: v09-supervised-assessment
weight: 370
needs: "Un [avaluador provat](/ca/guides/0.9/evaluator/), permís per publicar-lo i un curs de prova amb un estudiant matriculat."
result: "Saps què veu l’estudiant després de la revisió i si la nota ha arribat al llibre de qualificacions del curs."
---

Amb l’**avaluació supervisada** decideixes quan executar l’avaluació, quins comentaris donar i quan enviar la nota. La proposta del model es manté en privat fins que revises el treball i decideixes què vols compartir.

## Abans d'obrir el curs {#before}

- Demana a qui administra el campus que connecti l'eina d'activitats. Per retornar notes, habilita la qualificació i permet que l'eina externa enviï puntuacions. Fes servir el mateix enllaç d'activitat per a docents i estudiants.
- Prepara un [assistent publicat amb una rúbrica](/ca/guides/0.9/rubrics/). Comprova el model i els permisos. L'avaluació envia al model configurat el text que extreu del PDF. Hi pot haver noms. Fes servir un servei autoritzat i treu les dades personals innecessàries.
- Prova tot l'exercici en un curs de prova amb un altre compte d'estudiant.

## Docent · Configura l'activitat {#setup}

1. Afegeix l'eina externa del LAMB al curs, desa els canvis i obre-la com a docent. Tria l'organització, **Avaluació supervisada** i un avaluador. Si la llista és buida, revisa l'organització seleccionada, la publicació de l'assistent, els teus permisos i la rúbrica vinculada.
2. Escriu el títol i l'enunciat que llegirà l'alumnat. En aquest exercici demana l'ordre del tokenitzador, el resultat i una explicació del recompte.
3. Tria on rep l'enunciat l'avaluador. L'opció recomanada l'afegeix a les instruccions de l'avaluador. També el pots posar abans de cada lliurament. Aquí l'assistent ja té l'enunciat complet i per això triem l'opció de no enviar-lo. Revisa aquest paràmetre a les activitats antigues.
4. Tria el lliurament individual o en grup. Per als grups, fixa un màxim de 2 a 20 estudiants. Indica el termini en el fus horari que es mostra, tria l'idioma i desa els canvis. L'activitat avisa quan s'ha acabat el termini. Per impedir-hi l'accés quan venci, configura també la disponibilitat al campus.

{{< capture src="/ca/guides/0.9/img/assessment-setup.png" alt="Exercici individual de tokenització amb l'enunciat ja inclòs a l'assistent i el termini a les 17:00 a Madrid." caption="El docent veu l'hora de Madrid. El mateix instant correspon a les 11:00 a Bogotà el 21 de gener de 2029." details="#screenshots" >}}

## Prepara un lliurament de prova {#submit}

Facilita a la classe la [guia de l’estudiant per lliurar un PDF](/ca/guides/0.9/student-submission/). Explica quines dades identificatives cal ometre. Els noms, telèfons i identificadors del text extret poden arribar al model. Revisa abans la [política de dades](/ca/privacy/).

Per practicar la revisió, demana a un estudiant de prova que lliuri `tokens.pdf` amb només el text `Output: 2`. Comprova que veus el fitxer al tauler docent. En treballs de grup revisa la llista de membres. Només qui ha fet el lliurament pot substituir el fitxer.

## Docent · Revisa i desa {#review}

1. Torna a obrir l'activitat, marca el lliurament i prem **Avaluació Automàtica**. Espera el resultat. Prem **Veure** per llegir els comentaris del model i contrastar-los amb el PDF original.
2. La [rúbrica d'exemple](/ca/guides/0.9/rubrics/#score) dona **3/10** si només hi ha el resultat. Revisa cada criteri, incloses les evidències de les figures que l'extracció de text hagi omès.
3. Prem **Editar Nota**, introdueix la nota final de 0 a 10 i escriu el comentari per a l'estudiant. Prem **Guardar**. La revisió queda desada al LAMB.

{{< capture src="/ca/guides/0.9/img/assessment-review.png" alt="Lliurament de Sam Costa amb la nota de 3 i la petició d'explicar el segon token." caption="El comentari final és del docent. Revisa'l abans d'enviar la nota." details="#screenshots" >}}

## Docent · Retorna la nota {#return}

Prem **Enviar Notes a Moodle**. Revisa el resultat de cada estudiant i comprova el llibre de qualificacions del curs. Amb LTI 1.1, l'activitat necessita una destinació per a les qualificacions. Amb LTI 1.3, el campus ha de permetre el servei de qualificacions (AGS). El campus adapta la nota a l'escala de l'activitat. En una altra prova del Moodle, un **8,9/10** va aparèixer com a **89/100**.

**Estudiant.** Torna-hi a entrar quan el docent publiqui la nota. Veuràs la qualificació confirmada i el seu comentari. Si la publicació continua pendent, consulta-ho amb el docent. El llibre de qualificacions i l'activitat poden mostrar escales diferents.

## Si alguna cosa falla {#help}

| Símptoma | Pas següent |
|---|---|
| El PDF no conté text llegible | Exporta un PDF amb text, comprova que pots copiar una frase i substitueix el fitxer. |
| S'ha interromput la consulta de l'estat | Prem **Consulta l’estat de l’avaluació** abans d'iniciar-ne una altra. Si s'ha perdut la connexió, la primera pot continuar en marxa. |
| L'avaluació falla o no hi ha cap nota vàlida | Revisa el PDF i la resposta del model si està disponible. Comprova l'avaluador, la rúbrica i el proveïdor. Corregeix el problema abans de repetir o introdueix una nota revisada a mà. |
| El campus no accepta la nota | Comprova els permisos, entra des del curs i demana a cada estudiant afectat que obri l'activitat després d'habilitar les qualificacions. Repeteix l'enviament i revisa el llibre de qualificacions. |

## Sobre les captures {#screenshots}

Captures del 16 de desembre de 2026 amb la versió preliminar del LAMB 0.9 amb xat natiu ([`d6c85bdf`](https://github.com/Lamb-Project/lamb/commit/d6c85bdf54a0f55811dae7ba26eebc3315758cd5)). S'hi han fet servir comptes ficticis, un PDF real i un simulador local del model. L'enviament de notes s'ha comprovat per separat amb el Moodle 4.5.
