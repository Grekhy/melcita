# Para mi Melcita

Sitio de regalos: cartas, escritos y nuestra primera Navidad con un contador en vivo. Funciona sin internet: las tipografías, los estilos y la música están guardados en la misma carpeta.

## Cómo abrirlo

Hacé doble clic en `index.html`.

## Cómo compartirlo

Enviá **la carpeta completa** (o un ZIP con todo), no solo `index.html`. Si mandás únicamente el HTML, va a abrirse sin estilos, sin tipografías y sin música.

## Estructura

```
melcita/
├─ index.html                 Página principal
├─ README.md                  Esta guía
└─ assets/
   ├─ css/
   │  └─ styles.css           Todos los estilos
   ├─ js/
   │  └─ app.js               Textos (CONFIG) y funcionamiento
   ├─ fonts/
   │  ├─ fonts.css            Declaración de las tipografías locales
   │  ├─ caveat-latin.woff2
   │  ├─ fraunces-latin.woff2
   │  ├─ fraunces-italic-latin.woff2
   │  └─ karla-latin.woff2
   └─ audio/
      ├─ melody.wav           Melodía suave en loop (la que suena)
      └─ melody-alternativa.wav  Melodía corta de respaldo
```

## Dónde editar

- **Textos, cartas, escritos y Navidad:** `assets/js/app.js`, dentro del bloque `CONFIG` que está al principio. El Regalo 03 vive en `CONFIG.texts.home` (la tarjeta) y `CONFIG.navidad` (el contador y la carta).
- **Contador de Navidad:** en `CONFIG.navidad.startDate`, con el formato `[año, mes, día]` (por ejemplo, `[2026, 8, 13]`). El contador arranca a las 00:00 de ese día, en hora local.
- **Colores y diseño:** `assets/css/styles.css`, dentro de `:root`.
- **Música:** reemplazá `assets/audio/melody.wav` por otro archivo con el mismo nombre. Para que el loop quede prolijo, conviene que el audio empiece y termine en silencio. Si querés escuchar la versión corta que quedó de respaldo, renombrá `melody-alternativa.wav` como `melody.wav`.

## La música

Arranca sola si el navegador lo permite. Si lo bloquea, empieza con el primer clic o tecla. El botón de música de la barra superior (el ícono de nota) la activa o desactiva, y el navegador recuerda esa elección.

## Notas

- No hace falta servidor: funciona abriendo el archivo directamente.
- Secciones disponibles: `#inicio`, `#cartas`, `#escritos` y `#navidad`.
- Si cambiás los textos, guardá el archivo y recargá la página con `Ctrl + F5`.
