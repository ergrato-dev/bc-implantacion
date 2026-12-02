# Misión 6 — Seguridad y respaldo 🔐 (semana 6)

> Auditoría sorpresa: la contraseña de la base está escrita en `compose.yaml` y no hay un solo
> respaldo. Sin esto, el jefe final no aparece.

## Objetivo

1. Sacar la contraseña de `compose.yaml` a `.env` (el archivo que no se versiona).
2. Crear el rol de respaldo de tu ficha con **solo lectura**: puede leer todo y no puede escribir.
3. Hacer un respaldo cifrado con restic en `partida/respaldos/restic`, usando ese rol.

## Lo que comprueba `./reto verificar`

- La contraseña ya no aparece en `compose.yaml`.
- El rol existe, inicia sesión, no es superusuario, tiene `SELECT` y no tiene `INSERT`.
- Hay al menos una instantánea en el repositorio restic (con la `RESTIC_PASSWORD` de `.env`).
- La sección "Misión 6" de la bitácora tiene al menos 15 palabras.

## Pistas

### Pista 1

Compose sustituye `${VARIABLE}` con los valores de `.env`. Para los permisos, recuerda la
práctica de roles de la semana 6 (`CREATE ROLE`, `GRANT`). restic no se instala: se usa su
imagen `restic/restic:0.19.1` con `docker run`.

### Pista 2

- En `.env`: `POSTGRES_PASSWORD=<la contraseña actual>`; en `compose.yaml`, cámbiala (dos
  sitios) por `${POSTGRES_PASSWORD}` y aplica con `docker compose up -d`. No la cambies:
  la base ya se creó con ella.
- `pg_dump` necesita leer tablas **y secuencias**.
- `docker run --env-file .env` le pasa `RESTIC_PASSWORD` a restic; `--user "$(id -u):$(id -g)"`
  evita que los archivos queden de root. `pg_dump -Fc ... | restic backup --stdin` respalda sin
  archivos intermedios.

### Pista 3

Cambia `<bd>`, `<usuario>` y `<rol>` por los de tu ficha:

```bash
docker compose exec -T db psql -U <usuario> -d <bd> \
  -c "CREATE ROLE <rol> LOGIN" \
  -c "GRANT SELECT ON ALL TABLES IN SCHEMA public TO <rol>" \
  -c "GRANT SELECT ON ALL SEQUENCES IN SCHEMA public TO <rol>"

restic_() { docker run --rm -i --user "$(id -u):$(id -g)" -v "$PWD/respaldos:/r" --env-file .env restic/restic:0.19.1 --no-cache -r /r/restic "$@"; }
restic_ init
docker compose exec -T db pg_dump -U <rol> -Fc <bd> | restic_ backup --stdin --stdin-filename <bd>.dump
restic_ snapshots
```
