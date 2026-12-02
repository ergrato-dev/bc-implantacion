# 🚨 Reto final — Operación Go-Live

[⬅️ Volver al bootcamp](../../README.md)

> Mañana sale a producción el sistema de **tu dominio**. El equipo anterior dejó el servidor a
> medio configurar y con varias trampas escondidas. Tienes **5 horas** para dejarlo en
> producción, protegido y documentado... y para sobrevivir al jefe final.

🎬 **Presentación para el arranque:** abre [`presentacion.html`](presentacion.html) en el navegador
(flechas para avanzar, `F` pantalla completa).

Reto **individual** y **formativo** de cierre de trimestre. Repasa las semanas 1 a 8 sobre un
entorno Docker que se genera a partir de tu dominio: el que te asignó el instructor y que ya
conoces de trimestres anteriores.

## 🎮 Cómo se juega

- `./reto iniciar "<tu dominio>"` crea tu entorno en `partida/`. Con tu dominio se eligen los
  nombres, puertos y **qué trampas te tocan**: tu entorno no es igual al de nadie.
- Resuelve las misiones en orden. Cada una tiene su enunciado en [`misiones/`](misiones/).
- `./reto verificar` revisa el estado **real** de tu entorno: si la misión está resuelta, ganas
  XP e insignia; si no, te dice qué falta.
- ¿Atascado? `./reto pista <N>` muestra la siguiente pista (cuestan 10, 20 y 40 XP). Úsalas sin
  miedo: el objetivo es avanzar, no quedarse bloqueado.
- Cada misión exige unas líneas tuyas en `partida/bitacora.md` con datos de tu dominio.
- El marcador web se actualiza solo: `http://marcador.localhost:<puerto>` (puerto en tu ficha).

## ✅ Requisitos

- Docker con Compose v2, unos 4 GB de RAM libres y `curl`.
- Las imágenes del bootcamp precargadas (`bash scripts/precargar-imagenes.sh` desde la raíz del repo).
- Haber hecho las prácticas de las semanas 1 a 8: el reto las reutiliza.

### Sin Internet en el aula

El reto funciona sin red si el instructor reparte el paquete del reto (USB o carpeta compartida):

```bash
docker load -i reto-final.tar   # una vez por equipo; luego ./reto iniciar no descarga nada
```

Solo el bonus de la misión 8 (auditoría de dependencias) necesita Internet.

## 🚀 Empezar

```bash
cd bootcamp/reto-final
./reto iniciar "Mi dominio"     # tarda unos minutos la primera vez
cat partida/ficha.md            # tus datos: base, usuario, puertos, valores de la misión 8
./reto verificar                # punto de partida: 0 XP
```

Todos los comandos de Docker de las misiones se ejecutan **dentro de `partida/`**; los de
`reto`, desde `bootcamp/reto-final/` (o `../reto` desde `partida/`).

## 🗺️ Misiones

| # | Misión | Semana | XP |
|:---:|---|:---:|:---:|
| 1 | [Reconocimiento](misiones/01-reconocimiento.md) | 1 | 100 |
| 2 | [Datos del dominio](misiones/02-datos-del-dominio.md) | 2 | 100 |
| 3 | [Liberación](misiones/03-liberacion.md) | 4 | 100 |
| 4 | [Dominio y proxy](misiones/04-dominio-y-proxy.md) | 3 | 100 |
| 5 | [Configuración y pruebas](misiones/05-configuracion-y-pruebas.md) | 5 | 100 |
| 6 | [Seguridad y respaldo](misiones/06-seguridad-y-respaldo.md) | 6 | 100 |
| 7 | [Despliegue con rollback](misiones/07-despliegue-con-rollback.md) | 7 | 100 |
| 8 | [Mantenimiento](misiones/08-mantenimiento.md) | 8 | 100 |
| 👾 | [Jefe final](misiones/09-jefe-final.md) | 1-8 | 200 |

La misión 4 va después de la 3 porque el proxy necesita la app arriba.

## 🏅 Niveles e insignias

| XP | Nivel |
|---:|---|
| 0 | Becario de guardia |
| 250 | Operador |
| 500 | Administrador |
| 800 | SRE |
| 1000 | Guardián del Go-Live |

Cada misión da su insignia. Extras: 🎯 Francotirador (3 misiones sin pistas), ⚡ Relámpago
(jefe en menos de 10 min, +50 XP), 🔎 Auditor (bonus de la misión 8, +50 XP) y 📓 Cronista
(bitácora completa).

## ⏱️ Agenda sugerida (5 h)

| Tiempo | Bloque |
|---|---|
| 0:00 - 0:15 | Arranque: `./reto iniciar`, leer la ficha, abrir el marcador |
| 0:15 - 1:15 | Misiones 1 y 2 |
| 1:15 - 2:30 | Misiones 3, 4 y 5 |
| 2:30 - 2:45 | Pausa |
| 2:45 - 4:00 | Misiones 6 y 7 |
| 4:00 - 4:30 | Misión 8 |
| 4:30 - 4:50 | Jefe final |
| 4:50 - 5:00 | `./reto informe` y entrega |

## 📄 Entrega

```bash
./reto informe      # genera informe-<slug>.md
```

Entrega ese archivo al instructor tal como sale. Lleva tus tiempos, tu XP, la huella de tu
base y tu bitácora, y termina con un **sello**: si el informe se edita a mano, el sello deja de
coincidir (`./reto sello informe-<slug>.md`). La evaluación es formativa:
[rúbrica](rubrica-evaluacion.md).

## 🧹 Al terminar

```bash
./reto borrar       # borra contenedores, volúmenes y partida/ (pide confirmación)
```

## Reglas

- Es individual: puedes conversar ideas, pero cada quien trabaja en su entorno y con su dominio.
- Las trampas, los nombres y los valores dependen de tu dominio: copiar comandos de otra persona
  no pasa las verificaciones.
- Sin datos reales: datos sintéticos de tu dominio, nunca personales.
- No edites `partida/.reto/` (es el estado del juego) ni el bloque del marcador en el Caddyfile.

---

## 🔗 Navegación

| ← Anterior | → Siguiente |
|-----------|-------------|
| [← Semana 08 — Mantenimiento, Soporte y Capacitación](../week-08-mantenimiento_soporte_y_capacitacion/README.md) | [Semana 09 — Aceptación y Entrega Formal →](../week-09-aceptacion_y_entrega_formal/README.md) |
