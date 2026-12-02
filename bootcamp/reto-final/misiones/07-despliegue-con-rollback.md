# Misión 7 — Despliegue con rollback ⏪ (semana 7)

> El equipo de desarrollo mandó la versión **1.0.1** (`partida/entrega-1.0.1/003_mejora.sql`).
> Hay que publicarla en el registro y desplegarla... y si falla, volver atrás sin drama.

## Objetivo

1. Publicar `1.0.0` en tu registro local (`localhost:<puerto_registro>` de tu ficha).
2. Construir, publicar y desplegar `1.0.1` (tu migración 002 + la 003 de la entrega).
3. Cuando falle, hacer **rollback** a `1.0.0` desde el registro.

## Lo que comprueba `./reto verificar`

- El registro tiene las etiquetas `1.0.0` y `1.0.1` de tu sistema.
- La app corre la imagen `localhost:<puerto_registro>/<slug>:1.0.0` y responde.
- La migración 003 no quedó aplicada.
- La sección "Misión 7" de la bitácora tiene al menos 15 palabras.

## Pistas

### Pista 1

La imagen se llama `${IMAGEN}:${APP_VERSION}` (mira `compose.yaml` y `.env`). Si `IMAGEN`
apunta al registro, `docker compose build app` y `docker compose push app` construyen y
publican con ese nombre. Desplegar otra versión = cambiar `APP_VERSION` y `docker compose up -d app`.

### Pista 2

- Para `1.0.0` ya tienes la imagen local: `docker tag` + `docker push`.
- La migración 003 falla dentro de una transacción: la base queda intacta y la app se cae.
  Léelo en `docker compose logs app`. Ese es el momento del rollback.
- Al volver a `1.0.0`, saca `003_mejora.sql` de `migraciones/` para no reconstruirla por error.

### Pista 3

Cambia `<reg>` (puerto del registro) y `<slug>`:

```bash
docker tag <slug>:1.0.0 localhost:<reg>/<slug>:1.0.0 && docker push localhost:<reg>/<slug>:1.0.0
cp entrega-1.0.1/003_mejora.sql migraciones/
# .env -> IMAGEN=localhost:<reg>/<slug> y APP_VERSION=1.0.1
docker compose build app && docker compose push app && docker compose up -d app
docker compose logs app        # falla: anótalo en la bitácora
# rollback: .env -> APP_VERSION=1.0.0
rm migraciones/003_mejora.sql
docker compose up -d --wait app
```
