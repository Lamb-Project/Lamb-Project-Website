---
title: "Sobre les captures"
description: "Comprova la versió, les dates i les condicions de les proves."
translationKey: v09-screenshots
weight: 400
---

## Quina versió s’hi mostra? {#build}

Les captures noves es van fer el 16 de desembre de 2026 amb [LAMB 0.9, revisió `d6c85bdf`](https://github.com/Lamb-Project/lamb/commit/d6c85bdf54a0f55811dae7ba26eebc3315758cd5). Mostren el programa en funcionament amb persones, cursos i documents ficticis. Es fa servir la llengua de la guia quan hi ha una captura disponible. Els altres exemples mostren els controls en anglès.

## Què es va comprovar? {#examples}

- A l’[exercici amb un fitxer](/ca/guides/0.9/files/) vam comprovar que la norma arribava al model només en el cas de l’assistent que tenia el fitxer. Un simulador local va donar respostes reproduïbles. La prova verifica què rep l’assistent i com desa el docent la valoració. Repeteix les preguntes amb el model autoritzat pel centre.
- A l’[exercici amb una col·lecció](/ca/guides/0.9/knowledge/) vam fer servir el servidor de bases de coneixement de LAMB i un servei de prova local per generar els vectors. La consulta va recuperar la frase que veus a la captura. La puntuació de similitud correspon a aquest exemple.
- El xat de l’alumnat va fer servir llançaments de prova signats. En un curs a part de Moodle 4.5 es va comprovar la primera entrada, l’obertura en una altra pestanya i el retorn a la mateixa conversa.
- A l’exercici amb PDF, un simulador local va retornar una puntuació reproduïble. S’hi mostra la revisió docent. Un altre model pot proposar una altra nota.
- Les guies de [codis de Creator](/ca/guides/0.9/creator-codes/#screenshots) i [nombres aleatoris](/ca/guides/0.9/prompt-filters/#screenshots) indiquen quins exemples anteriors conserven. Si els controls difereixen, comprova la revisió i els paràmetres de l’organització.

[Torna a les guies de la 0.9](/ca/guides/0.9/)
