# Misión 5 — Configuración y pruebas 🩺 (semana 5)

> La app arranca, pero Docker no sabe si está sana. Sin healthcheck no hay monitoreo ni
> despliegue seguro.

## Objetivo

1. Dejar el contenedor `app` en estado **healthy**.
2. Correr la prueba de humo de la app de referencia contra tu nombre en el proxy y guardar la
   salida en `partida/evidencias/smoke.txt`.

## Lo que comprueba `./reto verificar`

- `docker compose ps` muestra `app` como `(healthy)`.
- `evidencias/smoke.txt` termina con "todas las pruebas pasaron".
- La sección "Misión 5" de la bitácora tiene al menos 15 palabras.

## Pistas

### Pista 1

Mira la clave `healthcheck:` del servicio `app` en `compose.yaml` y compárala con el
`HEALTHCHECK` que ya trae `referencia/Dockerfile`. `docker inspect --format '{{json .State.Health}}' <contenedor>`
muestra por qué falla.

### Pista 2

Tres trampas posibles: el healthcheck está deshabilitado, usa un comando que no existe en la
imagen (¿hay `curl` en `python:3.13-slim`?) o consulta una ruta que no existe. Si borras la
línea `healthcheck:` de `app`, Compose usa el de la imagen.

### Pista 3

```bash
# 1. Borra la línea "healthcheck: ..." del servicio app en compose.yaml
docker compose up -d --wait app
# 2. Prueba de humo contra tu nombre (cambia slug y puerto por los de tu ficha)
CURL_OPTS="--resolve <slug>.localhost:<puerto>:127.0.0.1" \
  bash ../../../referencia/scripts/smoke-test.sh http://<slug>.localhost:<puerto> > evidencias/smoke.txt
cat evidencias/smoke.txt
```
