# Faro Stories — Presentación interactiva para WhatsApp y GitHub Pages

Presentación móvil tipo **Web Stories (9:16)** en HTML5, CSS3 y JavaScript puro, diseñada con estética Fluent oscura inspirada en Windows 11 para promocionar **Faro** en la Microsoft Store.

## Estructura del proyecto

```text
faro-stories/
├── index.html               # 5 diapositivas + etiquetas Open Graph (WhatsApp)
├── styles.css               # Diseño 9:16 Mobile-First, Fluent Glassmorphism y micro-animaciones
├── app.js                   # Gestos táctiles, teclado, interactividad y configuración central
├── README.md                # Esta guía
└── assets/
    ├── icon.png             # Logo oficial de Faro
    ├── og-cover.jpg         # Portada 1200×630 px para WhatsApp
    ├── demos/               # Carpeta lista para tus GIFs o capturas reales
    └── mascotas/            # Sprites reales de Faro (Farito, Shiro, Capi, Bit-0, Coral)
```

---

## 1. Vista previa rápida en tu PC

No requiere `npm` ni compilación. Puedes probarla abriendo `index.html` o levantando un servidor local:

```powershell
python -m http.server 8765 --directory faro-stories
```

Luego abre `http://localhost:8765` en tu navegador (y prueba el modo móvil en DevTools con `F12`).

---

## 2. Dónde pegar tu enlace de la Microsoft Store

1. En `index.html` (Slide 5), busca `href="[PEGA_AQUI_TU_LINK_DE_LA_STORE]"` y reemplázalo por tu URL real de la Microsoft Store.
2. En `app.js` (arriba del todo, en `FARO_CONFIG.storeUrl`), pega el mismo enlace real. Esto garantiza que tanto el botón principal como **"Copiar enlace para abrir en mi PC"** copien tu link directo de la Store.

---

## 3. Dónde colocar tus capturas de pantalla o GIFs reales

La Slide 2 incluye simulaciones interactivas de **OCR local**, **Traducción** y **Grabación** listas para usarse desde el primer segundo. Si prefieres mostrar tus capturas o GIFs reales de Faro:

1. Copia tus archivos dentro de `faro-stories/assets/demos/` (por ejemplo: `ocr.gif`, `traduccion.gif`, `grabar.gif`).
2. Abre `app.js` y completa las rutas en `FARO_CONFIG.demos`:

```js
demos: {
  ocr: "assets/demos/ocr.gif",
  traduccion: "assets/demos/traduccion.gif",
  grabar: "assets/demos/grabar.gif"
}
```

Si dejas un campo vacío (`""`), la diapositiva mantiene su demostración interactiva integrada.

---

## 4. Imagen de portada para WhatsApp (`1200×630 px`)

La portada `assets/og-cover.jpg` (`1200×630 px`, ~55 KB) muestra el logo del asistente de configuración: la "f" convertida en un faro blanco y rojo que alumbra el mar. Se genera desde `tools/og-cover.html` (el comando está al inicio de ese archivo). Si deseas cambiarla:

1. Reemplaza `assets/og-cover.jpg` por tu imagen final de **1200×630 px** (procura que pese menos de **300 KB** en PNG o JPG para que WhatsApp la cargue siempre).
2. En `index.html`, reemplaza `https://TU-USUARIO.github.io/TU-REPO/` por la URL pública real de tu sitio en las etiquetas:
   - `og:url`
   - `og:image`
   - `og:image:secure_url`
   - `twitter:image`

> **Importante:** WhatsApp **no lee rutas relativas** (`assets/og-cover.jpg`) ni archivos locales; la etiqueta `og:image` debe tener la URL absoluta con `https://`.

---

## 5. Subir a GitHub Pages (gratis en 2 minutos)

1. Sube el contenido de `faro-stories/` a la raíz de un repositorio público en GitHub (por ejemplo `faro-stories` o dentro de `/docs` en tu repo web).
2. En GitHub, ve a **Settings → Pages → Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` y carpeta `/` (root).
3. Guarda y espera ~1 minuto a que aparezca tu enlace `https://TU-USUARIO.github.io/TU-REPO/`.
4. Antes de enviar por WhatsApp, valida que `og:image` apunte a esa URL exacta y pruébalo enviándotelo a tu propio chat.

> **Caché de WhatsApp:** si cambias la portada, sube el número de `?v=3` en `og:image` (p. ej. `?v=4`) para que WhatsApp descargue la nueva imagen.
