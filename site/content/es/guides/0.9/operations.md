---
title: "Investiga fallos, consumo y actualizaciones"
description: "Localiza el origen de una respuesta fallida, interpreta la cuota de un curso y ensaya un cambio de versión."
translationKey: v09-operations
weight: 200
needs: "Un servicio en marcha, la organización afectada y la hora local de una petición de prueba."
result: "Puedes localizar el servicio que atendió la petición y repetirla tras un cambio sin exponer datos del curso en el informe."
---

## Identifica el servicio que falló {#log}

En el panel de la organización, despliega **Registro de servicios**. Busca la hora del incidente teniendo en cuenta las zonas horarias. El registro agrupa fallos similares de una misma hora y cuenta las incidencias de 30 días. Actualizar vuelve a consultar el historial. Para comprobar la recuperación, repite una prueba inocua.

{{< capture src="/es/guides/0.9/img/service-log.png" alt="Registro de servicios con dos fallos del modelo agrupados en una entrada." caption="Comprueba el número de incidencias además del número de filas." >}}

- **Recuperación**. Consulta la colección directamente. Si devuelve el fragmento, revisa la base y el procesador de recuperación del asistente.
- **Modelo**. Revisa disponibilidad, credenciales y límites de peticiones. El administrador del sitio puede comparar organizaciones en **Admin**. [Referencia del registro](https://github.com/Lamb-Project/lamb/blob/d6c85bdf54a0f55811dae7ba26eebc3315758cd5/Documentation/organization-service-log.md).

## Interpreta el informe de acceso a modelos {#usage}

En **Settings → LLM access**, pulsa **Refresh usage**. Compara las cuotas comprometidas con los tokens consumidos. Despliega el curso y la actividad y descarga el CSV por modelo. Puede faltar el detalle de tokens pendientes. Un coste ausente es desconocido aunque conste el total de tokens. Las estimaciones usan tarifas actuales y omiten descuentos y otros cargos del proveedor.

## Comprueba la actualización en una copia {#upgrade}

[Restaura una copia en un entorno aislado](/es/guides/0.9/installation/#upgrade). Desactiva los envíos a servicios reales. Compara un docente, un estudiante, una actividad anterior, una conversación, un adjunto y una evaluación en ambas versiones. Resuelve las pérdidas de registros o permisos y verifica que puedes restaurar la versión anterior antes de programar el cambio.
