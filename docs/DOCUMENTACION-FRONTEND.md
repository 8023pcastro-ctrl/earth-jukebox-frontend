# Earth Jukebox · Documentación del front (diseño)

Esta guía explica **qué hace cada parte del código que interviene en el diseño**: la portada (`index.html`) y el explorador (`explorer.html`). Está pensada para que cualquiera del equipo entre al proyecto, vea qué se cambió y sepa dónde tocar.

- [1. Resumen y tecnologías](#1-resumen-y-tecnologías)
- [2. Mapa de archivos del front](#2-mapa-de-archivos-del-front)
- [3. Sistema de diseño](#3-sistema-de-diseño)
- [4. Portada (index)](#4-portada-index)
- [5. Explorador](#5-explorador)
- [6. Qué funciona y qué falta](#6-qué-funciona-y-qué-falta)
- [7. Cómo conectar una capa nueva](#7-cómo-conectar-una-capa-nueva)
- [8. Parámetros para ajustar el diseño](#8-parámetros-para-ajustar-el-diseño)
- [9. Cambios respecto a la versión anterior](#9-cambios-respecto-a-la-versión-anterior)
- [10. Pruebas realizadas y límites](#10-pruebas-realizadas-y-límites)
- [11. Puntos a vigilar](#11-puntos-a-vigilar)

---

## 1. Resumen y tecnologías

| Página | Qué es | Librería gráfica |
|---|---|---|
| `index.html` | Portada: Tierra holográfica 3D sobre un fondo de estrellas | **Three.js** (WebGL propio) |
| `explorer.html` | Explorador: globo con capas de datos, modo noche y señal sonora | **MapLibre GL JS** (proyección de globo) |

- Sin compilación ni `npm install`: HTML + CSS + JavaScript con módulos ES. Las librerías (Three.js, MapLibre, Bootstrap) se cargan por CDN.
- **No se usa ningún token.** El mapa usa el estilo de OpenFreeMap, el mapa base de NASA GIBS (Blue Marble) y teselas locales para el modo noche.
- Hay que abrir el proyecto con un servidor (Live Server), no con doble clic, porque los módulos ES lo exigen.
- La arquitectura sigue una regla: **la interfaz no llama directamente al mapa**. Los controles cambian el estado (`js/state/`) y el módulo del mapa lo sincroniza (`js/map/`).

---

## 2. Mapa de archivos del front

```text
index.html                      Portada
explorer.html                   Explorador
css/
  fonts.css                     @font-face (Funnel Sans, Inter, Space Grotesk)
  tokens.css                    Variables de diseño (colores, fuentes, espacios)
  base.css                      Reglas globales (tipografía, títulos)
  components.css                Botones, diálogo "Cómo funciona"...
  landing.css                   Estilos de la portada
  explorer.css                  Escenario del explorador + fondo de galaxia
  explorer-shell.css            Barra superior, paneles de cristal, controles
js/
  config.js                     Catálogo de capas (id, icono, colores, fuente de datos)
  core/                         css-tokens, animation-loop, resize, pointer-parallax, motion
  effects/
    starfield.js                Fondo de estrellas (portada Y explorador)
    dotted-globe.js             Escena 3D de la portada (parámetros DEFAULTS)
    globe/                      land-mask, shaders, planet, theme, hover-probe, pulses
  map/
    globe-map.js                Crea el mapa del explorador y sincroniza el estado
    gibs.js                     Construye las fuentes ráster de NASA GIBS
    auto-spin.js                Giro automático
    night-lights.js             Modo noche (luces de las ciudades)
    land-dots.js                Puntos sobre la tierra (para el brillo del cursor)
    hover-glow.js               Brillo de los puntos al pasar el cursor
  state/                        store.js (genérico) + app-store.js (estado y acciones)
  ui/                           layer-panel, mode-toggle, player, waveform, globe-status, icons, dialog
  audio/                        audio-engine.js, simulated-source.js
  pages/                        landing.js, explorer.js (arranque de cada página)
assets/
  fonts/ images/ favicon.svg    Recursos
  tiles/nightlights/            Teselas del modo noche (z0-z4, WebP, 3,8 MB)
tools/make-night-tiles.py       Regenera las teselas del modo noche
```

---

## 3. Sistema de diseño

### 3.1 Orden de carga de los CSS

| Página | Orden |
|---|---|
| Portada | Bootstrap → `fonts` → `tokens` → `base` → `components` → `landing` |
| Explorador | Bootstrap → MapLibre → `fonts` → `tokens` → `base` → `components` → `explorer` → `explorer-shell` |

Lo que se carga después gana. Por eso `explorer-shell.css` puede redefinir cosas de `components.css`.
> **Ojo:** `explorer-shell.css` empieza con un bloque `:root` que **redefine** algunos tokens (`--ej-border`, `--ej-text`, `--ej-accent`...) solo para el explorador. Si cambias un color en `tokens.css` y no se nota en el explorador, mira ahí.

### 3.2 Tipografía

| Token | Valor | Uso |
|---|---|---|
| `--ej-font-display` | `"Funnel Sans", "Space Grotesk", system-ui` | Títulos, marca, números del diálogo, paneles |
| `--ej-font-body` | `"Inter", system-ui…` | Texto normal |

- Funnel Sans se carga desde `assets/fonts/funnel-sans-v3-latin-regular.woff2`, que **solo tiene el peso 400**. Los textos con la fuente de títulos que se controlan desde el proyecto usan `font-weight: 400` (si se pide 600, el navegador inventa una negrita fea; los `h1`-`h3` de Bootstrap piden 500 y no tienen ese problema). Para una negrita real habría que añadir ese peso en `fonts.css`.
- `explorer.html` ya enlaza `fonts.css` (antes no lo hacía, y por eso el explorador no cargaba las fuentes locales).

### 3.3 Tokens de `tokens.css`

| Grupo | Tokens principales |
|---|---|
| Fondo y texto | `--ej-bg-deep` `#050912`, `--ej-bg-mid`, `--ej-surface`, `--ej-text`, `--ej-text-muted`, `--ej-border` |
| Acentos | `--ej-accent` `#409dff`, `--ej-accent-strong`, `--ej-fire`, `--ej-rain`, `--ej-star` |
| Globo de la portada | `--ej-globe-ocean`, `--ej-globe-land`, `--ej-globe-outline` (continentes), `--ej-globe-dot`, `--ej-globe-rim`, `--ej-globe-atmosphere`, `--ej-globe-highlight` |
| Explorador (nuevos) | `--ej-aerosol` `#ffb454`, `--ej-violet` `#8f7cff`, `--ej-teal` `#4fe0d0`, `--ej-night-glow` `#ffd9a0`, `--ej-glass` (fondo de los paneles), `--ej-glass-border` |
| Tamaños y movimiento | `--ej-text-hero`, `--ej-text-lead`, `--ej-space-*`, `--ej-radius-*`, `--ej-transition*`, `--ej-ease-out` |

`js/core/css-tokens.js` (`readCssToken`) permite leer estos tokens desde JavaScript; así el globo 3D y el mapa usan los mismos colores que el CSS.

### 3.4 Lenguaje visual del explorador

- **Cristal**: paneles con degradado azul oscuro translúcido, borde `--ej-glass-border`, desenfoque (`backdrop-filter`) y sombra.
- **Iconos de color**: cada capa tiene un icono dentro de un recuadro con degradado de su color. Los iconos están en `js/ui/icons.js` (una sola fuente) y se pintan con `data-icon="nombre"`.
- **Rampas de color por capa** (`ramp` en `config.js`): Incendios rojo → rosa → morado; Precipitación celeste → azul intenso; Aerosoles dorado → naranja → rosa. Se usan en el icono, el interruptor y el deslizador.
- **Interruptor y deslizador propios** (`.ej-switch`, `.ej-slider`): no dependen de Bootstrap.

---

## 4. Portada (index)

### 4.1 Estructura (`index.html` + `landing.css`)

```text
<canvas id="starfield">         estrellas (fondo)
<canvas id="globe-canvas">      Tierra 3D
<div class="landing__veil">     velo degradado para dar legibilidad al texto
<header class="landing__header">  marca (icono SVG + nombre) y botón "Cómo funciona"
<main class="landing__content">   eyebrow, título, descripción, botón "Explorar la Tierra", pilares
<footer> + <dialog id="about-dialog">
```

Cambios de diseño de la portada (ya aplicados):

| Qué | Dónde |
|---|---|
| Texto alineado a la izquierda (se quitó `text-center`) | `index.html`, `<main>`; `landing.css` → `.landing__content` (`width`, `margin-left: 6vw`, `text-align: left`) |
| Descripción y pilares descentrados | `.landing__tagline` (`max-width: 64ch`), `.landing__pillars` (`justify-content: flex-start`) |
| Icono de la marca (planeta + onda) | SVG en `index.html` + `.landing__brand-icon` en `landing.css` |
| Planeta más grande y desplazado a la derecha | `dotted-globe.js` → `planetScale`, `planetTop`, `layoutState.baseX` |

### 4.2 Arranque (`js/pages/landing.js`)

1. Enlaza el diálogo "Cómo funciona" (`ui/dialog.js`).
2. Arranca el campo de estrellas (`effects/starfield.js`).
3. Crea el globo (`createDottedGlobe`). Si WebGL falla, añade la clase `landing--static` y se muestra un fondo estático.
4. Detiene/reanuda todo al salir o volver a la página (`pagehide` / `pageshow`).
5. Al pulsar "Explorar la Tierra" hace una pequeña animación de salida (`is-leaving`) antes de navegar (se omite con "reducir movimiento").

### 4.3 La Tierra holográfica (`js/effects/`)

La misma imagen en blanco y negro (`assets/images/earth-water.png`, tierra negra / agua blanca) se usa **dos veces**: para colocar los puntos y como textura para dibujar los continentes.

```text
earth-water.png ──► land-mask.js ──┬─► positions (puntos sobre tierra)  ──► capa "dots"
                                   └─► texture + landIsDark             ──► capa "landSurface"
```

Capas del planeta, de dentro afuera (`globe/planet.js`):

| # | Capa | Qué hace |
|---|---|---|
| 1 | `body` | Esfera oscura: tapa la parte trasera del planeta |
| 2 | `landSurface` | **Continentes luminosos** (shader `LAND_FRAGMENT`): océano, tierra, línea de costa, resplandor de costa, textura de ruido, destellos y rejilla |
| 3 | `dots` | Puntos sobre la tierra. Reaccionan al cursor (`uHover`) y al cabezal de lectura (`uPlayhead`) |
| 4 | `glow` | Halo atmosférico exterior |
| — | pulsos | Anillos animados (`pulses.js`), puramente decorativos |

Archivos de `js/effects/globe/`:

| Archivo | Función |
|---|---|
| `land-mask.js` | Carga la imagen, decide qué es tierra (`isLand`), genera `positions` y la `texture` para el shader |
| `shaders.js` | Todos los shaders. `LAND_VERTEX`/`LAND_FRAGMENT` son los de los continentes; el resto (`SPHERE`, `BODY`, `DOT`, `GLOW`) son los originales |
| `planet.js` | Monta las capas y devuelve los uniforms para animarlas |
| `theme.js` | Lee los tokens CSS y los convierte en colores de Three.js |
| `hover-probe.js` | Traza un rayo desde el cursor hasta la esfera para iluminar los puntos cercanos |
| `pulses.js` | Anillos que aparecen cerca del cabezal de lectura |

**Detalles del shader de continentes (`LAND_FRAGMENT`):**
- Calcula latitud/longitud desde la posición 3D (no usa las UV de la esfera, que están giradas 90° respecto a la imagen).
- Línea de costa: compara cada píxel con sus vecinos a `uTexel * 0.5` → cuanto menor, más fina.
- La textura de la tierra es ruido 3D (`soft`) + destellos (`spark`); la rejilla marca meridianos y paralelos cada 15°.
- Colores: `uOcean`, `uLand`, `uOutline` salen de los tokens (`--ej-globe-ocean/-land/-outline`); `uAtmosphere` está fijo en `planet.js` (`0x32bcd0`).
- Intensidades: `uGrid` (rejilla) y `uSparkle` (destellos) en `planet.js`; a `0` se apagan.
- Los **puntos** siguen teniendo los colores de `--ej-globe-dot/-rim/-highlight`. Para que la costa se vea de un solo color, mantenerlos en la misma familia que `--ej-globe-outline`.

---

## 5. Explorador

### 5.1 Distribución de la pantalla

```text
┌───────────────────────────────────────────────────────────────────────┐
│ ◎ Earth Jukebox          (( MODO DEMOSTRACIÓN ))        🌙 Modo noche  │  ← explorer__nav
├───────────────────┐                                ┌──────────────────┤
│ Capas de datos    │                                │ Señal de         │
│  ▣ Incendios      │          GLOBO (MapLibre)      │ demostración     │
│  ▣ Precipitación  │      sobre galaxia (estrellas  │  Valor Tono Int. │
│  ▣ Aerosoles      │      + nebulosa)               │  forma de onda   │
│  [Ir a España]    │                                │  ▶ ──── volumen  │
└───────────────────┘          ( −  +  ◎ )           └──────────────────┘
```

Todo es `position: fixed` sobre el mapa. En pantallas ≤ 900 px los paneles pasan a ocupar el ancho, empiezan **plegados** y el de señal se coloca abajo.

### 5.2 HTML (`explorer.html`) y su conexión con el JS

| Elemento | id / atributo | Lo controla |
|---|---|---|
| Fondo de estrellas | `#starfield` | `explorer.js` → `createStarfield` |
| Interruptor modo noche | `#night-mode` | `ui/mode-toggle.js` |
| Lista de capas | `#layer-list` (vacía) | `ui/layer-panel.js` la rellena desde `config.js` |
| Botón España | `#fly-spain` | `explorer.js` → `globe.flyTo('spain')` |
| Paneles plegables | `[data-panel-toggle]` + `aria-controls` | `explorer.js` → `setPanelOpen` |
| Señal de demostración | `#player` + `data-player-*` / `data-readout-*` | `ui/player.js` |
| Mapa | `#map` dentro de `#globe-container` | `map/globe-map.js` |
| Estado de carga/error | `#globe-status-text` | `ui/globe-status.js` |
| Iconos | `data-icon="nombre"` | `ui/icons.js` → `mountIcons()` |

### 5.3 Flujo de datos

```text
Interruptor / deslizador / modo noche
          ↓  (setLayerVisible · setLayerOpacity · setNightMode)
     app-store.js   ←  estado: { layers, opacity, nightMode, selectedMarker }
          ↓  store.subscribe
   ┌──────┴───────────────────────────────┐
   layer-panel.js (repinta filas)     globe-map.js → sync(state)
   explorer.js (clase body.is-night)       ├─ syncLayers: visibilidad y opacidad de capas NASA
                                           └─ syncAppearance: modo noche, cielo, color de los puntos
```

### 5.4 Mapa (`js/map/`)

**`globe-map.js`** crea el mapa con proyección `globe` y estilo OpenFreeMap. Del estilo solo se conservan etiquetas (`place`, `water_name`, `boundary`); el mapa base es NASA Blue Marble. Orden de capas, de abajo arriba:

1. `nasa-blue-marble` (mapa base de día)
2. `night-lights` (modo noche, transparente de día)
3. capas de datos de NASA (`aerosol` hoy; `fire` y `rain` cuando tengan `source`)
4. `ej-land-dots` (puntos del cursor)
5. etiquetas

Otros detalles:
- El fondo del contenedor es **transparente** para que se vea la galaxia detrás; la atmósfera se ajusta en `applyAtmosphere` (azul de día, azul profundo de noche).
- Si algo falla al cargar (20 s), `globe-status.js` muestra un mensaje de error.

**`gibs.js`**: convierte `{ layerId, matrixSet, maxZoom, format, time }` en una fuente ráster de GIBS. **`auto-spin.js`**: gira 2°/s hasta que el usuario interactúa o hace zoom > 3,5; respeta "reducir movimiento".

**Modo noche (`night-lights.js`)**
- Usa teselas generadas desde `earth_nightlights_10K.tif` (luces blancas sobre negro, 10800×5400). Se reproyecta de equirrectangular a Web Mercator (lo que MapLibre necesita) y se guarda con transparencia: **luces ámbar sobre fondo transparente**.
- Al activar el modo noche: la capa `night-lights` sube a opacidad 1 y el mapa de día se oscurece (`raster-brightness-max: 0.2`, `raster-saturation: -0.4`), quedando como silueta tenue bajo las luces. El cambio dura 0,9 s.
- El cielo pasa a azul profundo y los puntos del cursor a tono cálido (`--ej-night-glow`).
- Para regenerar las teselas (otro mapa, otros colores):
  ```bash
  pip install pillow numpy
  python tools/make-night-tiles.py ruta/earth_nightlights_10K.tif
  ```
  Los colores de las luces están al inicio del script (`LOW`, `HIGH`).

**Brillo del cursor (`land-dots.js` + `hover-glow.js`)**
- `land-dots.js` genera ~4.600 puntos sobre la tierra firme (red de Fibonacci filtrada con la misma imagen en blanco y negro) y los añade como capa `circle`. Reposo: casi invisibles (opacidad 0,1). Se ocultan a partir del zoom 4,5.
- `hover-glow.js` escucha el movimiento del cursor, busca los puntos a ≤ 85 px (solo los de la cara visible del globo) y les asigna un brillo suave (*feature-state* `glow`). Al alejarse se apagan poco a poco. También se recalcula mientras el globo gira solo.
- Resultado: la misma sensación que las bolitas de la portada, pero sobre el mapa real.

### 5.5 Interfaz (`js/ui/`)

| Módulo | Qué hace |
|---|---|
| `layer-panel.js` | Genera una fila por capa del catálogo: icono de color, nombre, insignia (*Prueba* / *Pendiente*), interruptor y **deslizador de intensidad** (= opacidad de la capa). Las capas sin `source` quedan desactivadas pero con su diseño listo |
| `mode-toggle.js` | Sincroniza el interruptor de modo noche con el estado |
| `player.js` | Panel "Señal de demostración": pide el valor a una fuente (hoy simulada), lo convierte en tono/intensidad, muestra los tres indicadores y controla reproducir/pausar y volumen |
| `waveform.js` | Dibuja la forma de onda en el `<canvas>` usando el analizador del motor de audio |
| `globe-status.js` | Marca el globo como listo o con error |
| `icons.js` | Iconos de línea (flame, drops, haze, moon, layers, pin, signal, gauge, tone, level, speaker, globe) |
| `dialog.js` | Diálogo "Cómo funciona" de la portada |

**Audio** (`js/audio/`): `simulated-source.js` genera un valor 0-1 que oscila con el tiempo (etiquetado "Simulado"). `audio-engine.js` (Web Audio API) lo convierte en frecuencia (110 Hz, 3 octavas) e intensidad con dos osciladores. Cuando haya datos reales basta con pasar otra fuente a `initPlayer(root, { source })` con el mismo método `getValue()`.

### 5.6 Estilos (`explorer.css` y `explorer-shell.css`)

`explorer.css`: estructura (`.explorer`, `.explorer__stage`, `.globe`, `.globe__map`, `.globe__status`) y **fondo de galaxia**:
- `.explorer .starfield`: el canvas de estrellas a pantalla completa.
- `.explorer::before`: nebulosa (manchas violeta y azul) y una banda diagonal tipo Vía Láctea hechas solo con degradados CSS.

`explorer-shell.css` por secciones: interruptor y deslizador → barra superior (marca, chip centrado, modo noche) → paneles de cristal → botones → lista de capas (`.ej-layer`) → panel de señal (`.ej-stat`, `.ej-wave`, `.ej-play`, `.ej-volume`) → controles de zoom de MapLibre (píldora centrada abajo) → adaptación a pantallas pequeñas (≤ 1280, 900 y 760 px) → "reducir movimiento".

El modo noche añade la clase `is-night` al `<body>`: el interruptor y la marca pasan a tono cálido.

---

## 6. Qué funciona y qué falta

| Función | Estado | Notas |
|---|---|---|
| Portada: Tierra holográfica, estrellas, interacción con cursor | ✅ Funciona | Decorativa; no representa datos científicos |
| Globo del explorador (giro, arrastre, zoom, España) | ✅ Funciona | |
| Fondo de galaxia | ✅ Funciona | |
| Capa **Aerosoles** (NASA GIBS) | 🟡 Prueba | Imagen fija del 9-abr-2014. Activar/desactivar e intensidad funcionan |
| Capa **Incendios** | ⏳ Diseño listo, sin datos | Falta `source` en `config.js` |
| Capa **Precipitación** | ⏳ Diseño listo, sin datos | Falta `source` en `config.js` |
| **Modo noche** | ✅ Funciona | Luces de ciudades con teselas locales |
| **Brillo del cursor** sobre el globo | ✅ Funciona | |
| Señal de demostración (sonido, onda, volumen) | ✅ Funciona | Con datos **simulados** |
| Recoloreado de capas (precipitación azul, incendios rojo→morado, aerosoles) | 🟡 Parcial | Los colores ya están definidos (`ramp`) para iconos y deslizadores. Aplicarlos al **mapa** necesita datos reales; ver 8.3 |
| Leyendas, unidades y fechas | ⏳ Pendiente | Ya lo indicaba el README |
| Información de un punto o región seleccionado | ⏳ Pendiente | `selectedMarker` existe en el estado pero nada lo usa |
| Datos numéricos reales para el sonido | ⏳ Pendiente | Sustituir `simulated-source.js` |
| Conexión con backend | ⏳ Pendiente | |

### Lo que NO se añadió de la imagen de referencia

La imagen incluía elementos que **no existen en el programa**, así que no se han creado: capas de satélites, escombros espaciales, campo magnético, viento solar y densidad atmosférica; botones *Analyze* y *Clear*; espectro de frecuencias; "Source identification"; "Data stream status". Si en el futuro se programan, el diseño de panel y filas ya admite añadirlos.

### Lo que sí se añadió respecto al código base

- Deslizador de **intensidad por capa** (es la opacidad; funciona con la capa de aerosoles).
- Sistema de iconos de color y rampas de color por capa.
- Modo noche funcional (teselas + script generador).
- Brillo al pasar el cursor (puntos de tierra + efecto).
- Fondo de galaxia en el explorador.
- Interruptor y deslizador propios; estilo de los controles de zoom.
- Estado `opacity` en `app-store.js` y acción `setLayerOpacity`.
- Clase `is-night` en el `<body>`.

---

## 7. Cómo conectar una capa nueva

1. Abre `js/config.js` y descomenta/añade `source` en la capa (`fire` o `rain`):
   ```js
   source: { layerId: 'NOMBRE_CAPA_GIBS', matrixSet: 'GoogleMapsCompatible_LevelN', maxZoom: N, format: 'png', time: 'AAAA-MM-DD' },
   ```
   Los valores exactos (nombre, `matrixSet`, formato y si necesita fecha) hay que **comprobarlos en el catálogo de NASA GIBS**. Candidatas habituales: `IMERG_Precipitation_Rate` (precipitación) y capas de *Thermal Anomalies* de MODIS/VIIRS (incendios).
2. Eso es todo: `globe-map.js` crea la fuente y la capa, `layer-panel.js` activa el interruptor y el deslizador, y la insignia pasa de *Pendiente* a *Prueba*.
3. Opcional: ajusta el color con `paint` (ver 8.3).
4. Cuando los datos sean definitivos, cambiar la insignia (`layer-panel.js`) y añadir leyenda/unidades/fecha.

---

## 8. Parámetros para ajustar el diseño

### 8.1 Portada

| Qué | Dónde | Parámetro |
|---|---|---|
| Tamaño / posición del planeta | `dotted-globe.js` → `DEFAULTS` | `planetScale`, `planetTop`, `layoutState.baseX` |
| Grosor de la línea de costa | `shaders.js` → `LAND_FRAGMENT` | `vec2 e = uTexel * 0.5` (menor = más fina) |
| Nitidez de las costas | `dotted-globe.js` → `DEFAULTS` | `maskWidth` / `maskHeight` (1440 / 720 = más nítido) |
| Rejilla y destellos | `planet.js` | `uGrid`, `uSparkle` |
| Colores de continentes y océano | `tokens.css` | `--ej-globe-land`, `-ocean`, `-outline` |
| Colores de puntos y halo | `tokens.css` | `--ej-globe-dot`, `-rim`, `-highlight`, `-atmosphere` |
| Velocidad de giro, cabezal, pulsos | `dotted-globe.js` | `spinSpeed`, `playheadSpeed`, `pulseCount` |

### 8.2 Explorador

| Qué | Dónde | Parámetro |
|---|---|---|
| Colores de cada capa | `config.js` | `ramp` |
| Opacidad inicial de cada capa | `config.js` | `defaultOpacity` |
| Fuerza del oscurecimiento de noche | `night-lights.js` | `0.2` (brillo) y `-0.4` (saturación) |
| Color de las luces | `tools/make-night-tiles.py` | `LOW`, `HIGH` (hay que regenerar) |
| Colores del cielo de día/noche | `globe-map.js` → `applyAtmosphere` | `sky-color`, `horizon-color`, `fog-color` |
| Tamaño y rapidez del brillo del cursor | `hover-glow.js` | `RADIUS_PX`, `RISE`, `FALL` |
| Densidad y aspecto de los puntos | `land-dots.js` | `candidates` (16000), radio y opacidad del `paint`, `maxzoom` |
| Velocidad de giro del globo | `auto-spin.js` | `DEGREES_PER_SECOND`, `MAX_ZOOM` |
| Colores de interfaz | `tokens.css` | `--ej-violet`, `--ej-teal`, `--ej-glass*`… |
| Anchos de paneles | `explorer-shell.css` | `.ej-panel--layers`, `.ej-panel--signal` |
| Estrellas | `effects/starfield.js` | (compartido con la portada) |
| Nebulosa | `explorer.css` → `.explorer::before` | los `rgba(...)` de los degradados |

### 8.3 Recoloreado de las capas de datos

Las capas ráster de NASA llegan **ya coloreadas** desde GIBS (con su propia paleta). MapLibre solo permite retocarlas con estos ajustes, que se escriben en `paint` dentro de `config.js`:

| Propiedad | Efecto |
|---|---|
| `raster-hue-rotate` (0-360) | Desplaza todos los colores (p. ej., de amarillos/rojos hacia violetas) |
| `raster-saturation` (-1 a 1) | Más o menos colorido |
| `raster-contrast` (-1 a 1) | Zonas intensas más marcadas |
| `raster-brightness-min/max` | Recorta o aclara tonos |

Para la capa de aerosoles hay valores de partida (`saturation: 0.25`, `contrast: 0.1`) y `hue-rotate: 0`: **el tono hay que ajustarlo a ojo** mirando el mapa. Un cambio de colores totalmente a medida (p. ej., "mucha precipitación = azul intenso" con una paleta propia) requiere, cuando haya datos reales, o bien teselas ya coloreadas con esa paleta, o bien un shader propio. Se puede plantear entonces.

---

## 9. Cambios respecto a la versión anterior

**Archivos nuevos**

| Archivo | Para qué |
|---|---|
| `js/map/night-lights.js` | Modo noche |
| `js/map/land-dots.js` | Puntos de tierra |
| `js/map/hover-glow.js` | Brillo del cursor |
| `js/ui/icons.js` | Iconos |
| `assets/tiles/nightlights/` | 341 teselas del modo noche |
| `tools/make-night-tiles.py` | Generador de teselas |
| `docs/DOCUMENTACION-FRONTEND.md` | Esta guía |

**Archivos modificados**

| Archivo | Cambio |
|---|---|
| `explorer.html` | Nueva distribución (barra, panel de capas a la izquierda, señal a la derecha), canvas de estrellas, `fonts.css`, favicon |
| `css/explorer-shell.css` | Reescrito (diseño de cristal) |
| `css/explorer.css` | Escenario transparente + fondo de galaxia |
| `css/tokens.css` | Bloque nuevo de tokens del explorador |
| `js/config.js` | Cada capa gana `icon`, `ramp`, `defaultOpacity` y (aerosoles) `paint`; aerosoles usa `--ej-aerosol` |
| `js/state/app-store.js` | `opacity` y `setLayerOpacity` |
| `js/ui/layer-panel.js` | Filas nuevas (icono, insignia, interruptor, deslizador) |
| `js/map/globe-map.js` | Capas de noche y puntos, opacidad, atmósfera, fondo transparente |
| `js/pages/explorer.js` | Iconos, estrellas, paneles plegables, clase `is-night` |
| `js/effects/globe/planet.js` | Océano y borde de continentes desde los tokens CSS |
| `css/landing.css`, `css/components.css` | `font-weight: 400` en textos con Funnel Sans (evita negrita falsa) |
| `README.md` | Actualizado: el explorador usa MapLibre, no Mapbox, y no necesita token |

---

## 10. Pruebas realizadas y límites

Se probó en un Chromium de pruebas **sin acceso a internet**, así que MapLibre, Bootstrap y Three.js (que vienen por CDN) se sustituyeron por simulaciones.

Comprobado:
- ✅ La página carga sin errores de JavaScript ni de CSS.
- ✅ El diseño en 1440×810, 1100×700 y 390×844 (móvil, con paneles plegados y desplegados).
- ✅ Las filas de capas (Incendios y Precipitación desactivadas, Aerosoles activa), el interruptor, el deslizador y el modo noche llegan a las llamadas correctas del mapa y en el orden de capas esperado.
- ✅ El brillo del cursor: al acercar el ratón se iluminan unos 260 puntos y al salir se apagan todos.
- ✅ Los puntos de tierra (4.637, 29 % del total) caen sobre los continentes.
- ✅ Las teselas del modo noche: reproyección correcta (se ven bien Europa y España).
- ✅ Sintaxis de todos los archivos JS.

**No comprobado** (necesita abrir el proyecto con internet):
- El aspecto real del globo con MapLibre (modo noche, atmósfera, rotación).
- El color real de la capa de aerosoles tras los ajustes (`hue-rotate` por afinar).
- El render de la Tierra de la portada con los cambios de color por tokens (no se pudo cargar Three.js).
- Rendimiento del brillo del cursor en equipos modestos.

### Lista de comprobación al abrirlo
1. Portada: el planeta se ve con continentes luminosos y el título con Funnel Sans.
2. Explorador: el globo flota sobre las estrellas y la nebulosa (si hay un recuadro oscuro detrás, avísalo).
3. Activar **Modo noche**: el globo se oscurece y aparecen luces amarillas en las zonas pobladas.
4. Mover el cursor por el globo: los puntos cercanos se iluminan con una estela suave.
5. Activar **Aerosoles** y mover su deslizador: la capa cambia de intensidad.
6. Reproducir la señal: se oye el tono y la onda se mueve.

---

## 11. Puntos a vigilar

- **Reglas CSS sin uso** en `explorer.css`: `.globe__placeholder`, `.panel-layers`, `.layer-item`, `.layer-dot`, y las de `.form-check-*`. Se pueden borrar cuando el equipo lo decida.
- **Bootstrap** sigue cargándose; la clase `visually-hidden` (texto solo para lectores de pantalla) viene de ahí.
- **Anchos**: con ventanas de menos de ~1100 px los paneles pueden tapar parte del globo. Si molesta, se puede reducir el zoom inicial (`INITIAL_VIEW` en `globe-map.js`).
- **Paneles en móvil**: empiezan plegados; para reproducir la señal hay que desplegar el panel inferior.
- **Peso de `assets/tiles/`**: 3,8 MB en 341 archivos. Es normal para un repositorio, pero conviene saberlo al clonar.
- **Atribuciones**: el modo noche añade "NASA Earth Observatory"; el mapa mantiene sus atribuciones de OpenFreeMap y NASA GIBS.
