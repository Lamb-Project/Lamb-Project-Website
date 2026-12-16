---
title: "Tria l’enllaç adequat per al campus virtual"
description: "Registra una activitat de curs, un accés docent a Creator o un assistent publicat amb LTI 1.1 o 1.3."
translationKey: v09-lti
weight: 270
---

Per a una classe nova, comença amb l’**activitat de curs**. Un docent la configura una vegada. Cada estudiant fa servir el mateix enllaç amb la seva identitat del campus. Fes servir els altres enllaços quan en necessitis la destinació específica.

## Quina pàgina s’ha d’obrir? {#routes}

| Destinació | Ruta de llançament LTI 1.1 | Paràmetres personalitzats LTI 1.3 |
|---|---|---|
| [Activitat de curs](/ca/guides/0.9/publishing/) | `/lamb/v1/lti/launch` | Omet `lamb_tool` |
| Creator | `/lamb/v1/lti_creator/launch` | `lamb_tool=creator` + `organization=<slug>` |
| Un assistent publicat | `/lamb/v1/lti_users/lti` | `lamb_tool=assistant` + `assistant=<clau-de-publicació>` |

A **1.1**, fes servir la parella de clau i secret de la fila corresponent. Provenen, respectivament, dels paràmetres globals d’activitat, de la configuració de Creator de l’organització i de la publicació individual. Restringeix l’enllaç de Creator al professorat. Una publicació directa es pot obrir sense l’avís del xat de curs nou. Explica a l’alumnat qui hi té accés abans de fer servir aquesta via.

A **1.3**, tots tres fan servir les adreces comunes d’inici i llançament de més avall. Introdueix cada paràmetre per separat al campus. Substitueix l’identificador curt de l’organització o la clau de publicació. No hi escriguis secrets ni credencials de comptes.

## Registra LTI 1.3 manualment {#register}

1. Als paràmetres LTI de l’administrador del sistema, copia les adreces HTTPS públiques d’inici (`/lamb/v1/lti/login`), llançament i redirecció (`/lamb/v1/lti/launch`) i claus públiques (`/lamb/v1/lti/jwks`).
2. Crea l’eina externa al campus i introdueix-hi les adreces. Per retornar notes, habilita el servei de qualificacions i proporciona una columna per a l’activitat.
3. Registra a LAMB l’emissor, els identificadors de client i desplegament i les adreces d’autorització, testimoni i claus de la plataforma. Tria les organitzacions i les destinacions de notes permeses. Prova-ho amb dos comptes a [Moodle](/ca/guides/0.9/moodle/) o al teu campus.

[Pantalles de registre](/ca/releases/0.9/#lti-13) · [Referència tècnica](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/architecture/lti_landscape.md)
