# Rescate Geográfico & Turbo 15

**Juego desarrollado por Leo Mora para su hijo Samu.**

Un juego educativo para aprender capitales, continentes y datos curiosos de 69 países, con rondas relámpago de multiplicaciones del 1 al 15 (Turbo ×15).

## Jugar

👉 https://elmoraso84.github.io/Juego-Samu/

### Instalar como app en Android

1. Abre el enlace en **Chrome**.
2. Toca el menú **⋮** y elige **Instalar app** (o **Agregar a pantalla principal**).
3. Aparece el ícono del juego en el celular. Después de abrirlo una vez, funciona sin internet.

## Qué trae

- Bandera del país, luego dos retos: su capital y su continente.
- Pista del Explorador si se equivoca, y puede volver a intentar.
- Cápsula de Dato Curioso al rescatar cada país.
- Turbo ×15 cada 3 países, con tablas del 6 al 15 sobre todo.
- Nivel diario: cada día que juega sube un nivel (hasta 10) y el reto se pone más difícil.
- Modo Jefe Final, selector de continente, racha, escudos, 19 medallas y un Pasaporte.
- El progreso se guarda en el navegador del dispositivo. Se borra desde **Medallas → Borrar todo el progreso**.

## Archivos

- `index.html`: todo el juego (HTML, CSS y JavaScript en un solo archivo).
- `manifest.webmanifest`, `sw.js`, `icon-*.png`: lo necesario para instalarlo como app y jugar sin internet.

Para agregar países, edita la lista `DATA` dentro de `index.html`. Al actualizar el juego, cambia `VERSION` en `sw.js` para que el celular descargue la versión nueva.
