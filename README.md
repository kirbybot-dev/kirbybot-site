# KirbyBot — Sitio personal

Sitio personal construido con [Astro](https://astro.build): hero, sobre mí, proyectos, blog (Markdown) y links, con fondo Matrix y terminal interactiva.

## Instalación

Necesitas tener [Node.js](https://nodejs.org) instalado (versión 18 o más reciente).

```bash
npm install
```

## Comandos

| Comando | Qué hace |
|---|---|
| `npm run dev` | Levanta el sitio en local (`http://localhost:4321`) con recarga automática |
| `npm run build` | Genera la versión final del sitio en la carpeta `dist/` |
| `npm run preview` | Sirve localmente la versión de `dist/` para revisarla antes de publicar |

## Publicar un post nuevo en el blog

1. Crea un archivo `.md` nuevo dentro de `src/content/blog/`, por ejemplo `mi-nuevo-post.md`.
2. Copia este formato al inicio del archivo:

```markdown
---
title: "Título del post"
description: "Descripción corta para SEO y para la lista del blog."
date: 2025-02-01
tags: ["tag1", "tag2"]
---

Aquí escribes el contenido en Markdown normal.

## Subtítulo

Texto, **negritas**, `código`, listas, etc.
```

3. Guarda, haz `git push` (si usas un hosting conectado a GitHub) — el post aparece solo, ordenado por fecha, sin tocar ningún componente.

## Qué personalizar

- **Datos personales y redes** → `src/pages/index.astro`, arrays `projects` y `socialLinks` al inicio del archivo.
- **Colores y tipografía** → `src/styles/global.css`, sección `:root`.
- **Dominio real** → `astro.config.mjs`, campo `site`.
- **Comandos de la terminal** → `src/components/InteractiveTerminal.astro`, objeto `responses`.
- **Intensidad del efecto Matrix** → `src/components/MatrixBackground.astro`, propiedad CSS `opacity` de `#matrix-bg`.

## Desplegar

Este sitio es 100% estático, así que funciona gratis en cualquiera de estos:

- [Vercel](https://vercel.com) — conecta el repo de GitHub, detecta Astro automáticamente.
- [Netlify](https://netlify.com) — igual, conexión directa con GitHub.
- [GitHub Pages](https://pages.github.com) — requiere configurar `base` en `astro.config.mjs` si no usas un dominio propio.

## Estructura del proyecto

```
src/
├── components/      Piezas reutilizables (Navbar, Footer, ProjectCard, Terminal, Matrix)
├── content/blog/     Tus posts en Markdown — aquí publicas
├── layouts/          BaseLayout.astro envuelve cada página
├── pages/             Cada archivo aquí = una URL real del sitio
│   ├── index.astro    → /
│   └── blog/
│       ├── index.astro   → /blog
│       └── [slug].astro  → /blog/cualquier-post
└── styles/            CSS global y variables de diseño
```
