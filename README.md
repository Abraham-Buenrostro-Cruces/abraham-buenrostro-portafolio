# Portafolio web — Abraham Buenrostro Cruces

Sitio personal estático, inspirado en la estructura de `ollincan.com` pero con
marca, contenido y paleta propios.

---

## Stack

Deliberadamente mínimo. **Cero dependencias, cero instalaciones, cero build.**

| Pieza | Qué se usa | Por qué |
|---|---|---|
| Estructura | HTML5 semántico | Se lee tal cual; no hay capa que traduzca |
| Estilos | CSS puro con *custom properties* (`--variables`) | Todo el color vive en `:root`; cambias un token y cambia el sitio |
| Animación | `@keyframes` + `transform` + `stroke-dashoffset` | Tres técnicas distintas a propósito, para que veas el abanico |
| Gráficos | SVG **inline** | Al ser parte del DOM, el CSS lo puede pintar y animar |
| Interacción | JavaScript vanilla (~70 líneas) | Alternar paneles y traducir no necesita React |
| Bilingüe | `data-en="..."` + `localStorage` | Sin librería de i18n, sin archivos de traducción |
| Tipografía | Inter, desde Google Fonts | Único recurso externo del sitio |

Lo que **no** hay: npm, bundler, framework, backend, base de datos, analytics.

---

## Archivos

```
portafolio-web/
├── index.html    Portada: logo animado + navegación en píldora + links
├── cv.html       CV completo, tema claro, imprimible (Ctrl+P → PDF)
├── favicon.svg   Ícono de pestaña
└── README.md     Este archivo
```

Cada página es **autocontenida**: su CSS y su JS van dentro del mismo `.html`.
Es la decisión que hace que el proyecto se abra con doble clic.

---

## Cómo funciona el botón ES / EN

El español vive en el HTML, tal cual. El inglés vive en un atributo:

```html
<h2 data-en="Experience">Experiencia</h2>
```

Al cambiar de idioma, el JS recorre `document.querySelectorAll('[data-en]')`,
guarda el español original en `data-es` (una sola vez) e intercambia el
`innerHTML`. Nada más:

```js
el.innerHTML = (lang === 'en') ? el.dataset.en : el.dataset.es;
```

Detalles que valen la pena:

- **`data-en` acepta HTML**, no sólo texto. Por eso los bullets con `<strong>`
  se traducen completos. Ojo: dentro del atributo usa comillas **simples**
  (`<span class='todo'>`), porque las dobles cierran el atributo.
- **`data-tab` no se traduce.** Es la llave interna que usa el JS; si la
  traduces, se rompen las pestañas. Separar "llave" de "texto visible" es la
  regla de oro de cualquier i18n, con o sin framework.
- **`document.documentElement.lang`** se actualiza también. Importa para
  lectores de pantalla y para el corrector ortográfico del navegador.
- **El idioma se recuerda** en `localStorage` y se comparte entre `index.html`
  y `cv.html`, porque `localStorage` es por origen, no por página.
- **El CV se imprime en el idioma activo.** Pones EN, Ctrl+P, y sale tu
  résumé en inglés.
- La fecha del footer se vuelve a pintar tras el cambio, con
  `toLocaleDateString('en-US')` o `('es-MX')` según toque.

Para agregar texto traducible nuevo: escríbelo en español y ponle su `data-en`.
Ya está — no hay que registrar nada en el JS.

Este enfoque es perfecto hasta ~2 idiomas y unas cuantas páginas. Si algún día
crece, el siguiente paso es un objeto `{es:{...}, en:{...}}` con llaves, y luego
sí una librería.

---

## Cómo verlo

Doble clic en `index.html`. Ya está.

Si quieres un servidor local de verdad (necesario más adelante, cuando uses
`fetch` o rutas limpias):

```bash
python -m http.server 8000
```

y abres `http://localhost:8000`.

---

## Qué falta por completar

Todo lo pendiente está marcado en el código con `TODO:` y se ve en ámbar
cursivo dentro del CV:

- **cv.html** — teléfono, nombre de la empresa actual, fecha de inicio,
  nombre de la consultora, años de docencia, título e institución de la
  licenciatura

LinkedIn y GitHub ya están enlazados en ambas páginas.

Búscalos con `Ctrl+F` → `TODO` o `pendiente`.

---

## Ejercicios sugeridos

En orden de dificultad, para que el sitio te enseñe algo y no sólo te sirva:

1. **Cambia la marca.** En `index.html`, modifica `--flux-400` y observa cómo
   se propaga a logo, bordes, hover y puntos. Ese es el valor real de los tokens.
2. **Agrega una tercera pestaña** ("Escritura", por ejemplo). Necesitas: un
   `<button data-tab="...">`, un `<div class="panel" id="panel-...">` y una
   línea en el objeto `panels` del script.
3. **Revisa el inglés del CV.** Es una traducción de trabajo, no una revisión
   de un nativo. Léela en voz alta y ajústala: es de los ejercicios de inglés
   más rentables que puedes hacer, porque es tu propio contenido.
4. **Modo claro/oscuro.** Redefine los tokens dentro de
   `@media (prefers-color-scheme: light)` — no toques ni una regla más.
5. **Página de proyecto.** Crea `monerepo.html` reutilizando el CSS del CV y
   enlázala desde el panel de Proyectos (quitando la clase `coming`).
   No olvides sus `data-en`.
6. **Diagrama del pipeline en SVG.** Dibuja Oracle → Glue → S3 → Redshift con
   la misma técnica de `stroke-dashoffset` del logo. Es el ejercicio que más
   te va a servir profesionalmente.

---

## Publicarlo (cuando quieras)

Opciones gratuitas, de menor a mayor fricción:

- **GitHub Pages** — subes el repo, activas Pages, queda en
  `usuario.github.io/portafolio`. Lo más directo para un sitio estático.
- **Cloudflare Pages** o **Netlify** — arrastras la carpeta, obtienes HTTPS y
  dominio propio si lo compras.
- **VPS con nginx** — es lo que hace `ollincan.com`. Más control, pero tú
  administras el servidor.

Nota: `ollincan.com` "protege" su sección privada con una contraseña escrita
en el JavaScript del cliente. Eso oculta, **no** protege: cualquiera lo lee con
Ctrl+U. Si algún día necesitas privacidad real, eso requiere servidor.
