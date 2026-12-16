---
title: "Crea assistents en equip"
description: "Convida un altre docent, comprova els permisos i organitza un taller pràctic de RAG per a l’alumnat."
translationKey: v09-teams
weight: 190
---

Un equip pertany a una organització, que aporta els models i n’assumeix el cost. Cadascú hi entra amb la seva identitat. Crea un equip a part per al taller de l’alumnat i evitaràs que els experiments modifiquin els assistents dels cursos.

## 1. Convida altres docents {#create}

1. Demana a l’administrador que habiliti els equips als paràmetres de l’organització. Obre **Equips → Crea un equip**, posa-hi un nom i confirma. En seràs el propietari.
2. A **Convida altres docents**, prem **Genera un codi**. Copia’l ara. Només es mostra una vegada. Envia’l en privat a les persones convidades.
3. L’altra persona entra a **Equips → Uneix-te a un equip**, introdueix el codi i prem **Obre l’equip**. Pot pertànyer a una altra organització. Comprova el nom de l’equip i el teu rol a la franja superior abans de crear res. **La meva feina** et torna als teus recursos.

{{< capture src="/en/guides/0.9/img/team-owner.png" alt="El propietari de Calculus pot obrir l’equip, convidar altres docents i veure’n els membres." caption="La invitació a l’equip dona accés a la feina compartida. El codi de Creator serveix per incorporar-se a una organització des del campus." >}}

## 2. Acordeu qui canvia cada cosa {#roles}

- **Els membres** poden crear, editar i provar assistents, desar proves, pujar materials i crear, editar i esborrar bases de coneixement i rúbriques. Poden esborrar esborranys d’assistents. **Els canvis en un assistent publicat s’apliquen de seguida.** Comprova les instruccions noves en una altra conversa.
- **Només el propietari** publica, comparteix fora de l’equip segons les normes de l’organització i gestiona l’accés. Retira la publicació abans d’esborrar un assistent. Revoca el codi per impedir noves incorporacions. Per retirar l’accés a un membre, treu-lo de l’equip. La feina es conserva.

## 3. Prova un taller a classe {#workshop}

Com a propietari, crea un equip a part, per exemple `RAG Lab`. Obre una [activitat de curs](/ca/guides/0.9/lti/) nova com a docent, tria **Taller de RAG en equip**, selecciona l’equip i desa. Genera un codi de classe amb **Create class code** i dona’l a l’alumnat d’aquella activitat.

{{< capture src="/en/guides/0.9/img/workshop-setup.png" alt="El docent selecciona RAG Lab per al taller." caption="Els participants poden canviar o esborrar la feina compartida. Fes servir un equip de pràctiques." >}}

**L’alumnat** obre aquell mateix enllaç, escriu el codi de classe i entra en una altra pestanya. No necessita compte personal de Creator. El codi d’una altra activitat falla encara que totes dues facin servir el mateix equip. Per tornar-hi, cal obrir l’enllaç original. El propietari pot veure noms i accions.

{{< capture src="/en/guides/0.9/img/workshop-entry.png" alt="Es demana el codi de classe en entrar al taller." caption="Aquest taller no té termini, lliuraments ni notes." >}}

**Exercici.** Carrega el mateix manual breu en [dues bases de coneixement](/ca/guides/0.9/knowledge/) amb mides de fragment diferents. Fes la mateixa consulta a totes dues. Quin fragment conté la regla completa i l’excepció?
