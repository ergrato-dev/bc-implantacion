# Misión 3 — Liberación 📦 (semana 4)

> Hora de empaquetar la versión **1.0.0** de tu sistema y arrancarla. El equipo anterior dejó
> una trampa en la construcción o en la configuración.

## Objetivo

Construir la imagen de tu sistema (la app de referencia + tu migración 002) con la etiqueta
`1.0.0` y dejar el contenedor `app` corriendo, con tu tabla creada en la base.

## Lo que comprueba `./reto verificar`

- El contenedor `app` está corriendo y `/api/version` responde `1.0.0`.
- La migración `002_...` quedó registrada en `schema_migrations`.
- La sección "Misión 3" de la bitácora tiene al menos 15 palabras.

## Pistas

### Pista 1

Todo se maneja desde `partida/` con Compose: `docker compose up -d --build app`. Si algo
falla, lee el mensaje: `docker compose ps -a` y `docker compose logs app` cuentan la historia.
Revisa `Dockerfile`, `compose.yaml` y `.env`.

### Pista 2

Hay tres trampas posibles, y a ti te tocó una:
- La imagen base del `Dockerfile` no existe (`docker images reto-base`).
- Tu migración se copia a una carpeta que la app no lee (la app lee `/app/migrations`).
- La app busca la base de datos en un host equivocado: dentro de Compose, cada servicio se
  llama por su **nombre de servicio**, no por `localhost`.

### Pista 3

- Base: `FROM reto-base:1`.
- Copia: `COPY migraciones/ ./migrations/`.
- `.env`: `POSTGRES_HOST=db`.

Después: `docker compose up -d --build app` y `../reto verificar`.
