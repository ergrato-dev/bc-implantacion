# Misión 1 — Reconocimiento 🛰️ (semana 1)

> Antes de tocar nada, un buen implantador mira el terreno. ¿El servidor aguanta el sistema
> de tu dominio?

## Objetivo

Ejecutar el script de verificación de requisitos de la semana 1 en tu máquina y guardar la
salida completa como evidencia.

## Lo que comprueba `./reto verificar`

- `partida/evidencias/requisitos.txt` existe y contiene la línea `RESULTADO:` del script.
- La sección "Misión 1" de `partida/bitacora.md` tiene al menos 15 palabras tuyas.

## Pistas

### Pista 1

El script está en la práctica 02 de la semana 1: `verificar-requisitos.sh`. Lo que imprime en
pantalla se puede mandar a un archivo con `>`.

### Pista 2

Desde `partida/`, la ruta al script empieza por `../../week-01-plataforma_tecnologica_y_hardware/`.
Aunque algún requisito no se cumpla, la salida sirve como evidencia: anótalo en la bitácora.

### Pista 3

```bash
cd partida
bash ../../week-01-plataforma_tecnologica_y_hardware/2-practicas/02-script-verificacion-requisitos/verificar-requisitos.sh > evidencias/requisitos.txt
cat evidencias/requisitos.txt
```
