# Rescate Geográfico & Turbo 15

**Juego desarrollado por Leo Mora para su hijo Samu.**

Un juego educativo para aprender capitales, continentes, saludos, monedas y datos curiosos de los 194 países del mundo (los 193 de la ONU más el Vaticano), con rondas relámpago de multiplicaciones del 1 al 15 (Turbo ×15).

## Jugar

👉 https://elmoraso84.github.io/Juego-Samu/

### Instalar como app en Android

1. Abre el enlace en **Chrome**.
2. Toca el menú **⋮** y elige **Instalar app** (o **Agregar a pantalla principal**).
3. Aparece el ícono del juego en el celular. Después de abrirlo una vez, funciona sin internet.

## Qué trae

- Bandera del país, luego tres retos: su capital, su continente y cómo saludan o qué moneda usan.
- Pista del Explorador si se equivoca, y puede volver a intentar.
- Cápsula de Dato Curioso al rescatar cada país.
- Turbo ×15 cada 3 países, con tablas del 6 al 15 sobre todo.
- Nivel diario: cada día que juega sube un nivel (hasta 10) y el reto se pone más difícil.
- Mapa del mundo que se va pintando con cada país rescatado.
- País misterioso del día, con pistas y racha de detective.
- Un jefe final por continente (león, cóndor, dragón, lobo y tiburón).
- Explorador en 3D (hecho con [Three.js](https://threejs.org), incluido en la app para que funcione sin internet): se gira arrastrándolo y saluda al tocarlo. Tiene cabello, gafas, trajes, gorros y la bandera de su país en el pecho. Las mascotas también son 3D, y con ¡Despegar! se sube a su nave (cohete, globo, velero, avión, helicóptero, platillo, águila, dragón o cometa) y sale volando.
- Modo Maestro: escribir la capital (no importan tildes ni mayúsculas).
- Más modos: Mapa mudo, Banderas al revés, Ríos, montañas y maravillas, Colombia a fondo (32 departamentos) y Récord contra el reloj.
- Diamantes difíciles de conseguir y cofres misteriosos con objetos exclusivos al azar (raros, épicos y legendarios).
- Modo Jefe Final del Turbo, selector de continente, racha, escudos, 46 medallas y un Pasaporte.
- El progreso se guarda en el navegador del dispositivo. Se borra desde **Medallas → Borrar todo el progreso**.

## Archivos

- `index.html`: todo el juego (HTML, CSS y JavaScript en un solo archivo).
- `manifest.webmanifest`, `sw.js`, `icon-*.png`: lo necesario para instalarlo como app y jugar sin internet.

Para agregar países, edita la lista `DATA` dentro de `index.html`. Al actualizar el juego, cambia `VERSION` en `sw.js` para que el celular descargue la versión nueva.
