# blistartunivers

[![Website](https://img.shields.io/badge/Website-blistartunivers--afk.github.io-blue)]()
[![Build](https://img.shields.io/badge/Build-npm%20run%20build-orange)]()
[![License](https://img.shields.io/badge/License-MIT-blue)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

**Portal web y blog del ecosistema BLIST** — Sitio estático (HTML/CSS/JS vanilla) desplegado en GitHub Pages.

---

## 🌐 Qué es este repositorio

Este repo contiene **solo la web pública** de Blist Art Universe:

- **Página principal** (`index.html`) — Portal de entrada con enlaces a los componentes del ecosistema
- **Blog/Artículos** — Contenido sobre automatización, IA local, desarrollo en Termux/Android
- **Demo interactiva** (`/motor/`) — Motor de Imaginación (CPPN/NEAT, paletas, parallax 3D, WASM)
- **Build automatizado** — `npm run build` minifica y genera `/dist` para GitHub Pages

> ⚠️ **Este repo NO contiene el núcleo BLIST/SARA** (blistv12.py, kernel, agentes, memoria).
> El core es código privado en `blistartunivers-afk/blist-core`.

---

## 🛠 Stack técnico

| Capa | Tecnología |
|------|------------|
| **Generador** | Node.js + script custom (`scripts/build.mjs`) |
| **Frontend** | HTML5, CSS3, ES Modules (vanilla, sin framework) |
| **Minificación** | terser (JS), cssnano (CSS), html-minifier-terser (HTML) |
| **PWA** | Workbox (Service Worker, cache offline) |
| **Deploy** | GitHub Pages (branch `gh-pages` o `dist/` en `master`) |
| **CI/CD** | GitHub Actions (`.github/workflows/`) |
| **Calidad** | Lighthouse CI (budget en `lighthouse-budget.json`) |

---

## 🚀 Desarrollo local

```bash
# Requisitos: Node.js 18+
npm ci
npm run dev      # Sirve en http://localhost:8080 (live reload via serve)
npm run build    # Genera /dist optimizado para producción
npm run preview  # Sirve /dist en http://localhost:8080
```

**Estructura de fuentes:**
```
├── index.html              # Portal principal (fuente)
├── motor/
│   ├── index.html          # Demo Motor de Imaginación (fuente)
│   ├── dream-loader.v2.js  # Loader WASM/JS
│   ├── gallery/            # Assets de galería
│   ├── scripts/            # Módulos del motor
│   └── evolution-viewer.html
├── scripts/build.mjs       # Build personalizado
└── dist/                   # Generado (no commitear manualmente)
```

---

## 📦 Ecosistema BLIST (repos relacionados)

| Repo | Descripción | Público |
|------|-------------|---------|
| [`motor-imaginacion`](https://github.com/blistartunivers-afk/motor-imaginacion) | Generador CPPN/NEAT, paletas, parallax 3D, WASM | ✅ Sí |
| [`agentes`](https://github.com/blistartunivers-afk/agentes) | 6+ agentes especializados (Kaizen, Oracle, Learning, CyberSentinel, Compressor, InfoSync) | ✅ Sí |
| `blist-core` | Núcleo v12.1, loop autónomo, memoria episódica/vectorial, SARA | ❌ **Privado** |

---

## 🔗 Enlaces en producción

- **Portal/Blog:** https://blistartunivers-afk.github.io/blistartunivers/
- **Motor de Imaginación (demo):** https://blistartunivers-afk.github.io/motor-imaginacion/
- **Repositorio de agentes:** https://github.com/blistartunivers-afk/agentes

---

## 📄 Licencia

MIT — Ver [`LICENSE`](LICENSE) (si existe) o cabecera de archivos.

---

> Desarrollado por **EstivenBArt** · Blist Art Universe · Activo desde **2026-05-20**