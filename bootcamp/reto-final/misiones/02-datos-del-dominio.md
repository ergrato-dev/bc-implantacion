# Misión 2 — Datos del dominio 🧬 (semana 2)

> El sistema de biblioteca es solo la base: tu cliente es **tu dominio**. Hay que migrar su
> entidad principal a la base de datos.

## Objetivo

Escribir la migración `partida/migraciones/002_<tu_entidad>.sql` que cree la tabla principal
de tu dominio (por ejemplo `mascotas` para una veterinaria) con al menos 4 columnas y que
inserte **al menos 5 filas** de datos sintéticos de tu dominio.

Reglas: la tabla no depende de `libros` (sin llaves foráneas hacia ella) y los datos son
inventados, nunca personales.

## Lo que comprueba `./reto verificar`

- La migración se ejecuta sin errores en una base vacía de prueba.
- Crea una tabla (distinta de `libros`) con 5 filas o más.
- La sección "Misión 2" de la bitácora tiene al menos 15 palabras.

## Pistas

### Pista 1

Mira cómo está hecha la migración de la app de referencia: `referencia/api/migrations/001_libros.sql`.
Tu archivo sigue el mismo patrón: `CREATE TABLE` y luego `INSERT INTO ... VALUES`.

### Pista 2

La app aplica las migraciones en orden por nombre y registra cada una en `schema_migrations`:
por eso la tuya empieza por `002_`. Una columna `id SERIAL PRIMARY KEY` te ahorra numerar filas.

### Pista 3

Estructura (cambia nombres y columnas por los de tu dominio):

```sql
CREATE TABLE <entidad> (
    id      SERIAL PRIMARY KEY,
    nombre  VARCHAR(80) NOT NULL,
    <campo> VARCHAR(40) NOT NULL,
    <campo> DATE        NOT NULL
);

INSERT INTO <entidad> (nombre, <campo>, <campo>) VALUES
    ('...', '...', '2026-01-10'),
    -- ... 5 filas en total
    ('...', '...', '2026-03-02');
```
