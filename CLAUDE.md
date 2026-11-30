# Santa Helena del Valle IPS · sitio web

Sitio estático (HTML + CSS + JS, sin build) de **Santa Helena del Valle IPS**, institución de salud de
baja y mediana complejidad con 20 años en el Cesar y La Guajira (Colombia). Lema:
**"¡La Salud, nuestro compromiso!"**. Todo el contenido y la comunicación con el usuario van en español.

## Qué hace la página

- **Agendar cita**: formulario por pasos (sede → servicio → datos del paciente) que abre WhatsApp
  con el mensaje listo. La página no guarda datos.
- Sedes: **Valledupar**, **La Jagua de Ibirico** y **San Juan del Cesar**.
- Secciones: inicio (hero), respaldo institucional, agendar, servicios, noticias (carrusel),
  atención primaria, servicios de apoyo, sedes, nosotros, preguntas frecuentes, PQRS, para EPS y empresas.
- Pantalla de carga (una vez por sesión): logo con lema sobre el degradado azul institucional (`.intro`).
- **Noticias**: tarjetas `.post` en `index.html` (sección `#noticias`). Las actuales son **ejemplos**; reemplazar
  por noticias reales (la portada puede ser una foto `<img>` dentro de `.post__cover`).
- **PQRS** (`#pqrs`): formulario que abre el correo (`mailto:`) a siau@santahelenadelvalleips.com con copia a
  calidad@santahelenadelvalleips.com. El usuario elige entre escribir la PQRS en el formulario o adjuntar su
  propio documento en el correo (sin servidor el navegador no puede adjuntar archivos; no hay campo de archivo).
- Sonidos del formulario de citas: sintetizados con Web Audio en `script.js` (`sound(...)`), con botón para silenciarlos.
- **Voz de Helenita** (`media/voz/*.mp3`, `sound.voice(nombre)` en `script.js`, un solo `Audio` reutilizado para que
  el iPhone lo habilite con el primer toque): `saludo` «¡Hola! Soy Helenita. Con gusto le acompaño a agendar su cita.» (en el mismo toque, sin esperas),
  `paso1` (al llegar a la sección Agendar; no suena si la página pasa por ahí sola tras un enlace del menú), `paso2`, `paso3` (formulario) y `listo` (al enviar). En PC también se
  intenta al pasar el cursor por el inicio, pero los navegadores solo lo permiten si ya autorizan audio en el sitio.
  En PC, si el navegador bloquea el saludo, aparece el aviso «Haga clic para escucharme» (`#voice-hint`) en la burbuja.
  El mismo botón de parlante del formulario la silencia. Se generó con ElevenLabs (ver `helenita/ELEVENLABS.md`).
- Todos los enlaces internos (`#seccion`) centran la sección bajo la barra (`scrollToBook` para agendar,
  `scrollToSection` para el resto, en `script.js`). Desde "Nuestros servicios" el formulario siempre pide la sede primero.
- Contacto: **Atención al usuario** = WhatsApp 311 339 8988 (`https://wa.me/573113398988`) y línea (605) 588 5690
  ext. 201 a 301. Los móviles 314 535 6846 y 318 768 9174 van aparte como **Atención administrativa** (pedido de Nicolas, 30 nov 2026).

### Servicios y EPS por sede

- Fuente única en `script.js`: `AREAS` (áreas y servicios, usada en "Nuestros servicios" y en el formulario)
  y `SEDES` (servicios habilitados en el REPS y EPS/convenios de cada sede). Solo se publican servicios
  habilitados; la franja de especialidades de `index.html` debe coincidir con ellos.
- Habilitados: Valledupar 29, La Jagua de Ibirico 15, San Juan del Cesar 10.
- **Ocultos** (habilitados pero aún no se prestan): lista `OCULTOS` al inicio de `script.js`; hoy «Terapia respiratoria»
  (pedido de Nicolas, 18 nov 2026). Se activan quitándolos de esa lista.
- Horario de las 3 sedes: lun. a vie. 6:30 a. m. a 12:30 p. m. y 1:30 p. m. a 6:30 p. m. (tarjetas de `#sedes`). Domingos y festivos: por definir.

## Archivos

| Ruta | Contenido |
|---|---|
| `index.html`, `styles.css`, `script.js` | El sitio |
| `img/` | Logo sin fondo (`logo.png` sin lema, `logo-lema.png` con lema blanco para fondos oscuros), flor de la marca (`sol.png` marca de agua, `sol-solido.png`; los archivos conservan el nombre "sol"), imágenes de Helenita. Original vectorial: `img/fuentes/logo.pdf` |
| `media/` | Videos actuales de Helenita (con fondo); `media/voz/` voz de Helenita |
| `media/helenita/` | **Animaciones de Helenita sin fondo** (WebM transparente, MP4 para Safari, PNG) |
| `helenita/` | Todo lo de Helenita: reproductor, demo, recortador, versión vectorial |
| `fotos/` | Fotos de las sedes (ver `fotos/LEEME.txt`) |

## Marca

Manda el **manual de identidad corporativa 2026** (en la oficina: `marca/manual/manual-identidad-corporativa-2026.pdf`).
Aplicado a la web el 18 nov 2026:
- Colores (`styles.css`): azul claro `#1894D1` (`--blue`), amarillo claro `#FFF212` (`--gold`), amarillo ocre
  `#FFCC29` (`--gold-press`), azul institucional `#004BAD` (`--navy`/`--blue-deep`, fondos y botones) y degradado
  `#004BAD → #1679C6` en superficies grandes (pantalla de carga, cifras, territorial, pie, legales). Texto en azul oscuro
  `#0A2233` (`--ink`) y gris claro `#EFF4F7`. No introducir otros tonos.
- Eslogan oficial: **«¡La Salud, nuestro compromiso!»** (con «Salud» en mayúscula).
- Logos oficiales (`img/logo.png`, `img/logo-lema.png` con contorno blanco para fondos oscuros). Favicon `img/icono.png`
  (margarita con S). La margarita **nunca va sola**. Sin marcas de agua decorativas (Nicolas las quitó el 18 nov 2026); `img/margarita-s.png`
  (silueta con la S calada) queda solo en los separadores de la franja de especialidades.
- Tipografías: Bricolage Grotesque y Figtree **hasta tener licencia web de Eras ITC** (decisión de Nicolas, 18 nov 2026:
  los archivos de Eras que hay son de Office y no permiten publicarlos en la web).

## Helenita (la guía virtual)

Enfermera ilustrada, estilo 2D: cabello castaño rojizo con flequillo, trenza en la línea del cabello
y cola de caballo ondulada sobre el hombro derecho; ojos cafés grandes; scrub azul rey con cuello mao,
escote en V y el logo bordado en el pecho; pantalón azul rey. Referencias:
`img/helenita-referencia.jpg` (cuerpo) e `img/helenita-closeup.jpg` (rostro).

Animaciones sin fondo disponibles: `saludar`, `reposo`, `hablar`, `pensar`, `senalar`, `pulgar`. Se insertan con:

```html
<div data-helenita="saludar" aria-label="Helenita saludando"></div>
<script src="helenita/helenita-player.js" defer></script>
```

Detalles en `helenita/README.md`.

**Gorro de Navidad (prueba, no publicado):** `python3 helenita/tools/gorro.py <animación>` pega `helenita/navidad/gorro.png`
siguiendo la cabeza cuadro a cuadro y escribe en `media/helenita/navidad/`. Hecho solo para `saludar`; el usuario avisará
cuándo aplicarlo (a las 6 animaciones, y que aparezca en diciembre).

### Generar nuevas animaciones con ElevenLabs

Seguir **`helenita/ELEVENLABS.md`**: está el flujo de ElevenLabs ya armado (ids de nodos), los
prompts que funcionaron, los costos y el recorte del fondo verde. Puntos clave:

- Usar Kling 2.5 Turbo (~2.121 créditos por clip de 5 s, el más barato que funciona bien),
  con la imagen base como cuadro inicial **y** final para que haga loop.
- Estimar con `estimate_only` antes de generar; nunca repetir una generación para reintentar.
- Generar sobre verde y quitar el fondo con `python3 helenita/tools/keyer.py` (gratis).

## Convenciones

- **Qué se publica:** GitHub Pages publica todo el repositorio menos lo listado en `exclude` de `_config.yml`
  (notas internas como este archivo, `CONTEXTO-SANTA-HELENA.md`, y las carpetas de trabajo de Helenita, fuentes y
  pruebas). Si agregas notas o carpetas de trabajo, súmalas ahí.
- **Peso de Helenita:** las animaciones cargan solo al acercarse a la pantalla (`helenita-player.js`; la del inicio
  lleva `data-eager` para cargar enseguida). La imagen de espera es `.webp` (los `.png` quedan para el equipo, no se
  publican). Videos recomprimidos: WebM VP9 con transparencia `-crf 42`, MP4 apilado H.264 `-crf 26`.
- **Mapa de Google:** el iframe trae `data-src` y se carga al llegar a la sección de sedes (`script.js`).
- **Páginas legales:** `politica-de-datos.html` (cookies en `#cookies`) y `terminos.html`, con estilo `legal.css`,
  enlazadas en el pie y en las casillas de autorización de citas y PQRS. Textos aprobados por Nicolas el 8 nov 2026
  (Agente Textos Web y SEO, `entregas/textos-seo/2026-11-08-textos-legales-web.md` en la oficina), aún sin revisión
  del abogado: si cambia algo, actualizar las páginas. Las notas «[REVISIÓN DEL ABOGADO]» nunca van en la web.
- **Aviso de cookies** (`#cookie-note`): franja inferior con «Ver política» y «Entendido»; se recuerda en
  `localStorage` (`shv-cookies`). Si la página empieza a guardar algo nuevo en el navegador, añadirlo a la tabla de
  la sección 1.13 de la política. La nota «Información general de salud…» va solo en las noticias «Consejos de Helenita».

- **Hostinger (santahelenadelvalleips.com):** se publica con un ZIP de solo lo publicable (lo que deja `_config.yml`)
  más `.htaccess`. En `public_html` conviven otras carpetas con sistemas de la IPS (mesadeayuda, citas, control,
  nube, 2018, Backup2018…): el `.htaccess` solo fuerza https y quita www en todo el dominio; cabeceras de seguridad
  (CSP) y caché van únicamente en los archivos de la página nueva (marcados con variables de entorno); redirecciones
  del WordPress viejo y la página `404.html` solo si la dirección no existe y nunca dentro de una carpeta existente.
  No usar `DirectoryIndex`, `Options` ni `ErrorDocument` (se heredan a las subcarpetas). Canonical, metadatos para
  redes (`img/compartir.jpg`), `robots.txt`, `sitemap.xml` y el mensaje de WhatsApp apuntan a https://santahelenadelvalleips.com/.
- Sin dependencias ni paso de build: los archivos se sirven tal cual.
- **Caché:** `index.html` carga `styles.css`, `script.js` y el reproductor con `?v=AAAAMMDDx`. Al cambiar
  cualquiera de ellos, subir esa versión en los tres (si no, los celulares siguen mostrando la versión vieja).
- Para probar videos/reproductor, servir por HTTP: `python3 -m http.server` (no abrir con `file://`).
- **Rama oficial: `main`.** Todos los cambios del sitio se hacen, se confirman (commit) y se suben (push) en `main`.
- **Vista en vivo (artefacto):** https://claude.ai/artifact/2poqmHYxwFxYengX7qBsuA. Después de cada
  cambio, volver a publicarlo con la herramienta Artifact usando ese `url` (o el mismo `index.html`
  desde esta sesión) e incluir en `files` todos los archivos que use la página (CSS, JS, `img/`, `media/`).
  El mapa de Google (iframe) no se ve dentro del artefacto; en el sitio real sí.
