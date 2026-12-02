# Misión 9 — Jefe final 👾 (semanas 1-8)

> Todo marcha bien... hasta que alguien corre un script equivocado en producción.

## Objetivo

Cuando estés listo (misión 6 superada), invoca al jefe con `./reto jefe`. Vaciará todas las
tablas de tu sistema y empezará a contar el tiempo. Restaura los datos desde tu respaldo
restic hasta que la huella de la base sea la de antes del ataque.

Antes de invocarlo: ¿tu último respaldo tiene los datos actuales? Si no, haz uno nuevo.

## Lo que comprueba `./reto verificar`

- La huella (filas y checksum de cada tabla) es igual a la de antes del ataque.
- La sección "Misión 9" de la bitácora tiene al menos 15 palabras (incluye tu RTO).
- Bonus ⚡ Relámpago (+50 XP) si lo resuelves en menos de 10 minutos.

## Pistas

### Pista 1

Es la restauración de desastre de la semana 6: sacar el volcado de restic y entregárselo a
`pg_restore`. Detén la app mientras restauras para que nadie escriba en la base.

### Pista 2

`restic dump latest <archivo>` escribe el respaldo por la salida estándar: se puede encadenar
con `docker compose exec -T db pg_restore ...`. Las opciones `--clean --if-exists` borran y
recrean las tablas. Restaura con el usuario dueño de la base, no con el rol de respaldo.

### Pista 3

```bash
docker compose stop app
restic_() { docker run --rm -i --user "$(id -u):$(id -g)" -v "$PWD/respaldos:/r" --env-file .env restic/restic:0.19.1 --no-cache -r /r/restic "$@"; }
restic_ dump latest <bd>.dump | docker compose exec -T db pg_restore -U <usuario> -d <bd> --clean --if-exists
docker compose start app
../reto verificar
```
