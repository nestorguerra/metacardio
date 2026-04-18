# Metacardio 26 · App del asistente

App web mobile-first para los asistentes de **Metacardio 26**, el encuentro de innovación cardiovascular sostenible organizado por Daiichi Sankyo.

**📍 17–18 de Abril de 2026 · Bombas Gens, Valencia**

---

## ✨ Funcionalidades

- **En Vivo** — Detecta automáticamente la hora y muestra qué sesión está ocurriendo, la que viene después, progress bar en tiempo real y cuenta atrás si el evento aún no ha empezado.
- **Agenda completa** — Las dos jornadas con filtros por día (Vie 17 / Sáb mañana / Sáb tarde) y estado por sesión (En vivo / Próximo / Hecho).
- **Ponentes** — Todos los speakers con su horario, organización y rol. Incluye los 5 Metaworkshops y los proyectos cocreados (H. de la Plana + H. de Navarra).
- **Lugar** — Bombas Gens con enlace directo a Google Maps, información práctica (WiFi, hashtag, coffee breaks) y tips de Valencia.
- **Mi plan** — Favoritos, notas personales, progreso del evento.

Instalable como **PWA** (funciona offline una vez visitada).

---

## 🚀 Desplegar en GitHub Pages

### Opción 1: Subir archivos directamente (recomendado)

1. Crea un repositorio nuevo en GitHub (ej. `metacardio26`).
2. Sube **todos los archivos de esta carpeta** a la raíz del repo (incluyendo el archivo oculto `.nojekyll`).
3. Ve a **Settings → Pages** en tu repo.
4. En **Source**, selecciona:
   - **Branch:** `main`
   - **Folder:** `/ (root)`
5. Pulsa **Save**. GitHub te dará una URL del tipo `https://tu-usuario.github.io/metacardio26/` en ~1 minuto.

### Opción 2: GitHub Actions (auto-deploy)

Si prefieres, crea el archivo `.github/workflows/deploy.yml` con:

```yaml
name: Deploy to GitHub Pages
on:
  push:
    branches: [main]
permissions:
  contents: read
  pages: write
  id-token: write
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with:
          path: '.'
      - id: deployment
        uses: actions/deploy-pages@v4
```

Activa Pages con **Source: GitHub Actions** en Settings → Pages.

---

## 🌐 Dominio personalizado (opcional)

Si quieres usar un dominio tipo `app.metacardio.es`:

1. Crea un archivo `CNAME` en la raíz con el dominio:
   ```
   app.metacardio.es
   ```
2. En tu proveedor DNS, crea un registro **CNAME** apuntando a `tu-usuario.github.io`.
3. Activa **Enforce HTTPS** en Settings → Pages.

---

## 📁 Estructura del proyecto

```
.
├── index.html              # Entrada principal
├── app.js                  # App React compilada y minificada
├── styles.css              # Tailwind CSS compilado (solo clases usadas)
├── manifest.webmanifest    # PWA manifest
├── sw.js                   # Service Worker (offline)
├── favicon.svg             # Favicon vectorial
├── icons/                  # Iconos PWA (192, 512, maskable, apple-touch, og)
├── 404.html                # Redirige al index
├── robots.txt              # SEO
├── .nojekyll               # Desactiva Jekyll en GitHub Pages
└── README.md
```

---

## 🛠️ Stack técnico

- **React 18.3** (producción UMD desde unpkg)
- **Tailwind CSS 3** (precompilado a CSS estático, 14KB)
- **Vanilla JS** compilado con Babel (sin runtime transform)
- **Service Worker** con estrategia network-first para HTML, cache-first para assets
- **Google Fonts**: Antonio (display) + Mulish (body)

Sin dependencias en runtime: todo estático, cero build step al desplegar.

---

## 🎨 Estética

Paleta oficial de Metacardio 26:

- **Lima eléctrico** `#E3FF04` (acento principal)
- **Lima oscuro** `#deda00` (fondo)
- **Verde Daiichi** `#09a04a`
- **Negro tinta** `#0A0C00`
- **Gradiente Metacardio** (azul→lima→verde) para elementos destacados

Tipografía: **Antonio** para titulares (condensada, mayúsculas) + **Mulish** para cuerpo.

---

## 📝 Notas

- Los favoritos y notas se guardan solo en memoria durante la sesión (no persisten entre recargas). Si necesitas persistencia, añade `localStorage` en `app.js`.
- La detección de estado "En vivo" / "Próximo" / "Hecho" se basa en la hora local del dispositivo y las fechas del evento (17–18 Abril 2026).
- Si quieres actualizar el programa, edita el JSX original (`app.jsx`) y recompila con Babel, o edita directamente `app.js` (busca el array `SESSIONS`).

---

## 📄 Licencia

App no oficial desarrollada como recurso para asistentes. Contenido del programa cortesía de [metacardio.es](https://metacardio.es).

Hecho con ❤️ por NCompany para Metacardio 26.
