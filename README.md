# Earth Jukebox — Frontend


https://github.com/user-attachments/assets/551551a3-9f3d-4a3a-a409-bf1daef519c2



Interfaz web de Earth Jukebox, un prototipo para explorar datos
de observación de la Tierra y preparar su sonificación.

Proyecto para NASA Space Apps Challenge 2026.
No es un producto oficial de NASA.

## Mi papel

Earth Jukebox lo desarrollamos un equipo de 4 personas para el NASA Space Apps Challenge 2026.
Yo, Pamela Castro, me encargué del **frontend**: el diseño de la interfaz, la portada con la
Tierra 3D, el explorador con el globo interactivo, los paneles y controles, el reproductor de
sonido y la documentación del front (`docs/DOCUMENTACION-FRONTEND.md`).

Este repositorio recoge mi parte del proyecto. El backend en Python lo desarrollaron mis compañeros.

## Alcance del repositorio

Este repositorio contiene únicamente el frontend.

No incluye el backend de Python ni el proyecto antiguo de Unity.
El explorador actual utiliza MapLibre GL JS (proyección de globo) directamente en el
navegador, con estilo de OpenFreeMap y teselas de NASA GIBS. No necesita token.

## Funcionalidades actuales

- Portada espacial animada con Three.js.
- Tierra holográfica de la portada: continentes luminosos, rejilla, puntos e interacción con el puntero.
- Explorador con proyección de globo, atmósfera, fondo de galaxia y rotación automática.
- Navegación mediante arrastre y zoom; botón para desplazarse hasta España.
- Panel de capas generado desde un catálogo, con interruptor e intensidad por capa.
- Modo noche: luces de las ciudades (teselas generadas desde el mapa de luces nocturnas).
- Brillo de los puntos de tierra al pasar el cursor por el globo.
- Panel "Señal de demostración": sonido y forma de onda a partir de datos simulados.
- Estado compartido de la aplicación.
- Capa ráster de prueba de NASA GIBS (aerosoles).

## Funciones pendientes

- Integración de datos numéricos definitivos.
- Capas de incendios y precipitación.
- Información de puntos o regiones seleccionados.
- Leyendas, unidades y fechas de observación.
- Motor de sonificación.
- Recoloreado definitivo de las capas de datos (depende de las leyendas reales).
- Conexión con el backend.

No interpretar controles o carpetas preparados como funciones terminadas.

## Tecnologías

HTML, CSS, Bootstrap, JavaScript con módulos ES, Three.js
y MapLibre GL JS.

La versión actual no necesita Python ni `npm install` para ejecutarse.
Las librerías se cargan mediante CDN y algunos recursos son locales.

## Ejecutar en local

1. Clonar el repositorio y abrirlo en Visual Studio Code.
2. Instalar la extensión Live Server.
3. Abrir `index.html` con Live Server.
4. Pulsar "Explorar la Tierra".

Se necesita conexión a internet para MapLibre, las CDN, el estilo de OpenFreeMap
y las capas remotas de NASA GIBS. No hace falta ningún token.

No abrir el HTML con doble clic: los módulos JavaScript deben
ejecutarse desde un servidor HTTP.

## Organización

```text
assets/           Fuentes, imágenes, iconos y teselas del modo noche (assets/tiles/)
tools/            Scripts de apoyo (generador de teselas del modo noche)
docs/             Documentación del front
css/              Estilos compartidos y de cada página
js/core/          Utilidades reutilizables
js/effects/       Escena decorativa y efectos de la portada
js/map/           Integración de MapLibre, NASA GIBS, modo noche y puntos de tierra
js/pages/         Arranque de cada página
js/state/         Estado y acciones de la aplicación
js/ui/            Componentes de interfaz
js/config.js      Catálogo y configuración compartida
index.html        Portada
explorer.html     Explorador
```

Puede haber carpetas reservadas sin implementación, como audio.

## Flujo de la aplicación

### Portada

`js/pages/landing.js` coordina los efectos y la navegación.
El globo de puntos y sus pulsos son decorativos:
no representan observaciones científicas.

### Explorador

`js/pages/explorer.js` inicia el mapa y los controles.

```text
Interacción del usuario
        ↓
Acción en app-store.js
        ↓
Actualización del estado
        ↓
El módulo del mapa sincroniza las capas
```

- `js/config.js`: catálogo de capas.
- `js/state/store.js`: almacén genérico.
- `js/state/app-store.js`: estado y acciones del proyecto.
- `js/map/globe-map.js`: creación y sincronización del mapa.
- `js/map/gibs.js`: fuentes ráster de NASA GIBS.
- `js/map/auto-spin.js`: giro automático.

Los componentes de interfaz no deben llamar directamente a MapLibre.
La integración con el mapa debe concentrarse en `js/map/`.

## Estilos

- `tokens.css`: variables compartidas.
- `base.css`: reglas globales.
- `components.css`: componentes reutilizables.
- `landing.css`: portada.
- `explorer.css`: escenario del explorador y fondo de galaxia.
- `explorer-shell.css`: barra superior, paneles de cristal y controles del explorador.
- `fonts.css`: fuentes locales.

Reutilizar estilos y módulos existentes antes de duplicar código.

## Datos

El mapa base es contexto geográfico, no una observación de NASA.

La capa de aerosoles es una prueba histórica, no información actual.
Los datos simulados deberán etiquetarse como tales.

Las futuras capas científicas deben mostrar fuente, producto,
variable, unidad, fecha y limitaciones.

## Tokens y claves

El frontend no usa ningún token. Si en el futuro se añade uno, usar solo tokens
públicos, no subir su archivo local al repositorio y mantener visibles las atribuciones.

## Comprobación antes de compartir

- Portada y explorador cargan sin errores inesperados.
- Navegación, arrastre y zoom funcionan.
- La rotación se detiene al interactuar.
- "Ir a España" funciona.
- La capa de prueba responde al control.
- Las capas pendientes permanecen desactivadas.
- El modo noche muestra las luces de las ciudades y vuelve al día sin errores.
- Al pasar el cursor por el globo se iluminan los puntos cercanos.

## Créditos

MapLibre GL JS, OpenFreeMap, NASA GIBS, NASA Earth Observatory (luces nocturnas),
Three.js, Bootstrap, Funnel Sans, Inter y Space Grotesk.
