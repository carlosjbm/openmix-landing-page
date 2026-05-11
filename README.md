# OpenMix CLI — Landing Page

Landing page para **OpenMix CLI**, un asistente de línea de comandos para automatizar procesos de soporte ZUN en Windows.

## Tech Stack

- **Astro 6** — Framework web static
- **CSS puro** — Estilos con variables CSS, sin frameworks
- **Google Fonts** — Outfit (display) + JetBrains Mono (código)

## Diseño

- Estilo minimalista con paleta verde (#2E7D32) como color primario
- Tipografía: Outfit (display) + JetBrains Mono (código/terminal)
- Terminal animado en la sección hero
- Animaciones staggered en scroll
- Botón de copiar comando con feedback visual
- 100% responsive (mobile, tablet, desktop)

## Estructura del proyecto

```
src/
├── components/
│   ├── Nav.astro        — Navegación fija con glassmorphism
│   ├── Hero.astro       — Hero con terminal interactivo y botón copiar
│   ├── Features.astro   — Grid de características (6 cards)
│   ├── Commands.astro   — Referencia de comandos (8 cards)
│   ├── Docs.astro       — Documentación con ejemplos de código
│   └── Footer.astro     — Footer con enlaces y redes
├── layouts/
│   └── Layout.astro     — Layout global con CSS variables y reset
└── pages/
    └── index.astro      — Página principal
```

## Secciones

1. **Hero** — Terminal animado con preview de instalación y botón "copiar comando"
2. **Características** — 6 features: validación, actualización, versión, interactivo, clonación, backup
3. **Comandos** — Referencia completa de los 8 comandos disponibles
4. **Documentación** — Instalación, modo interactivo, comandos detallados, info de versión

## Comandos

```sh
npm run dev        # Dev server en localhost:4321
npm run build      # Build a ./dist/
npm run preview    # Preview del build
npm run astro -- sync   # Regenerar tipos Astro
```

## Requisitos

- Node.js >= 22.12.0
- npm

## Deployment

### Netlify (recomendado)

Configuración ya preparada en `netlify.toml`:

```toml
[build]
  command = "npm run build"
  publish = "dist"

[build.environment]
  NODE_VERSION = "22"
```

1. Push los cambios a GitHub
2. Conecta el repo en [app.netlify.com](https://app.netlify.com)
3. Netlify detectará el `netlify.toml` automáticamente

### Otros hosting

Build estático — cualquier hosting que sirva archivos estáticos sirve (Vercel, GitHub Pages, etc.).

```sh
npm run build
```

Genera `./dist/` listo para deploy.

## Clonar y ejecutar localmente

```sh
git clone https://github.com/carlosjbm/openmix-landing-page.git
cd openmix-landing-page
npm install
npm run dev
```

Abre [http://localhost:4321](http://localhost:4321)