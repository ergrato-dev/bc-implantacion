# Misión 4 — Dominio y proxy 🌐 (semana 3)

> Los usuarios no entran por un puerto suelto: entran por un **nombre**. Caddy publica tu
> sistema en `http://<slug>.localhost:<puerto>` (mira tu `ficha.md`)... o eso debería.

## Objetivo

Corregir `partida/caddy/Caddyfile` para que `http://<slug>.localhost:<puerto>/api/health`
responda `{"status":"ok", ...}` a través del proxy.

## Lo que comprueba `./reto verificar`

- `/api/health` responde `ok` pasando por Caddy con tu nombre.
- La sección "Misión 4" de la bitácora tiene al menos 15 palabras.

## Pistas

### Pista 1

Los navegadores resuelven cualquier `*.localhost` a tu propia máquina. `curl` antiguo no:
usa `curl --resolve <slug>.localhost:<puerto>:127.0.0.1 http://<slug>.localhost:<puerto>/api/health`
(es como escribir una línea en `/etc/hosts`, semana 3). Después de editar el Caddyfile:
`docker compose exec proxy caddy reload --config /etc/caddy/Caddyfile`.

### Pista 2

Compara el bloque de tu sistema con el del marcador, que sí funciona. Revisa letra por letra:
el nombre del sitio, el nombre del servicio de destino y su puerto. ¿En qué puerto escucha la
app? (`EXPOSE` en `referencia/Dockerfile`).

### Pista 3

El bloque correcto es:

```
http://<slug>.localhost {
	reverse_proxy app:8000
}
```
