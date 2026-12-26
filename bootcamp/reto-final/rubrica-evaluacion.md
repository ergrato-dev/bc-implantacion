# Rúbrica — Reto final "Operación Go-Live"

[⬅️ Volver al reto](README.md)

Evaluación **formativa**: el reto no suma a la nota. Sirve para que el aprendiz y el instructor
vean qué criterios del RAP están firmes antes del cierre y cuáles reforzar.

<!-- uso-ia:inicio -->
> [!IMPORTANT]
> **Condición para evaluar:** la entrega incluye `USO-IA.md` completo, según la
> [política de uso de IA](../../docs/uso-de-ia.md). Si falta, se devuelve sin nota y se puede corregir una vez. Ocultar
> el uso de IA se trata como plagio. Declararlo no baja la nota.
<!-- uso-ia:fin -->

## Criterios de evaluación y evidencias

| Criterio | Misiones | Evidencia en el informe |
|---|---|---|
| **CE-1** — Prepara la plataforma tecnológica, con base en las características del sistema operativo seleccionado | 3, 4, 5, 6 | Imagen 1.0.0 arriba, proxy con nombre, contenedor sano, secretos fuera de Compose |
| **CE-2** — Verifica el cumplimiento de las características mínimas de hardware requeridas para el software desarrollado | 1 | Salida del script de requisitos y su análisis en la bitácora |
| **CE-3** — Diseña el plan de migración de datos de acuerdo con las condiciones de implementación | 2 | Migración del dominio validada en base vacía |
| **CE-4** — Diseña el plan de respaldo de los datos para mitigar riesgos | 6, 9 | Respaldo cifrado con rol de solo lectura y restauración con huella igual y RTO |
| **CE-5** — Elabora el plan de instalación de acuerdo con las características del software a implantar | 3, 7, 8 | Liberación versionada, rollback desde el registro, rotación de logs y runbook |

## Niveles de desempeño

| Nivel | Qué muestra el informe | Lectura formativa |
|---|---|---|
| **Destacado** | 9 misiones, bitácora con datos del dominio en todas, RTO medido | Listo para el gate de la semana 9 |
| **Adecuado** | Misiones 1-6 y al menos dos de 7, 8 y jefe | Reforzar los criterios de las misiones pendientes |
| **En desarrollo** | Menos de 6 misiones | Repetir las prácticas de las semanas con misiones pendientes antes del gate |

Las pistas usadas no bajan el nivel: indican dónde conviene reforzar.

## Revisión del instructor

1. `./reto sello informe-<slug>.md`: el sello debe ser válido.
2. El dominio y el slug del informe son los que asignó el instructor.
3. La bitácora habla del dominio con datos propios. Bitácoras idénticas o genéricas entre dos
   aprendices se conversan con ellos.
4. Retroalimentación: un punto fuerte y un criterio a reforzar, con la misión que lo evidencia.
