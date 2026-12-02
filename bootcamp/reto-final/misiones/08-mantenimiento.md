# Misión 8 — Mantenimiento 🧰 (semana 8)

> El sistema ya está en producción. Ahora toca que siga vivo: logs que no llenen el disco y un
> runbook para que la persona de turno sepa qué hacer a las 3 a. m.

## Objetivo

1. Configurar la rotación de logs del servicio `app` con los valores de **tu ficha**.
2. Escribir `partida/runbook.md` para el incidente de **tu ficha**, con las secciones
   *Síntoma*, *Verificación*, *Acciones*, *Escalamiento* y *Cierre* (como en la semana 8).
3. **Bonus** (+50 XP, 🔎 Auditor): auditar las dependencias de la app y guardar la salida en
   `partida/evidencias/auditoria.txt` (necesita internet).

## Lo que comprueba `./reto verificar`

- El contenedor `app` tiene `max-size` y `max-file` iguales a los de tu ficha.
- `runbook.md` tiene las cinco secciones como títulos, habla de tu sistema y supera 80 palabras.
- La sección "Misión 8" de la bitácora tiene al menos 15 palabras.

## Pistas

### Pista 1

Busca `logging` en `referencia/deploy/compose.prod.yaml`: ahí está el patrón. Para el
runbook, la práctica 03 de la semana 8 tiene el formato. Para el bonus, la práctica 01 de la
semana 8 usa `pip-audit`.

### Pista 2

La rotación se aplica al **crear** el contenedor: después de editar `compose.yaml` corre
`docker compose up -d app`. Compruébalo con
`docker inspect --format '{{json .HostConfig.LogConfig}}' <contenedor>`.

### Pista 3

Dentro del servicio `app` de `compose.yaml` (valores de tu ficha):

```yaml
    logging:
      driver: json-file
      options:
        max-size: "<max-size>"
        max-file: "<max-file>"
```

Bonus: `docker run --rm -v "$PWD/../../../referencia/api:/api:ro" python:3.13-slim sh -c "pip install -q pip-audit && pip-audit -r /api/requirements.txt" > evidencias/auditoria.txt 2>&1`
