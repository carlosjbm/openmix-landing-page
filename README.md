# OpenMix CLI — Landing Page

Landing page para **OpenMix CLI**, un asistente de línea de comandos para automatizar procesos de soporte ZUN en Windows.

## Tech Stack

- **Astro 6** — Framework web static
- **CSS puro** — Estilos con variables CSS, sin frameworks
- **Google Fonts** — Outfit + JetBrains Mono

## Diseño

- Estilo minimalista con paleta verde (#2E7D32) como color primario
- Tipografía: Outfit (display) + JetBrains Mono (código/terminal)
- Terminal animado en la sección hero
- Animaciones staggered en scroll
- 100% responsive

## Estructura del proyecto

```
src/
├── components/
│   ├── Nav.astro        — Navegación fija con glassmorphism
│   ├── Hero.astro       — Sección hero con terminal interactivo
│   ├── Features.astro   — Grid de características (6 cards)
│   ├── Commands.astro   — Referencia de comandos (8 cards)
│   ├── Docs.astro       — Documentación con ejemplos de código
│   └── Footer.astro      — Footer con enlaces y redes
├── layouts/
│   └── Layout.astro     — Layout global con CSS variables y reset
└── pages/
    └── index.astro      — Página principal
```

## Secciones

1. **Hero** — Terminal animado con preview de instalación y comandos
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

Build estático — cualquier hosting (Vercel, Netlify, GitHub Pages) sirve.

```sh
npm run build
```

Genera `./dist/` listo para deploy.