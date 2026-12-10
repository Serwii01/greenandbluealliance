# Green & Blue Alliance

Web estática e informativa de Green & Blue Alliance, una organización de acción ambiental de Sevilla.
Producción: https://greenandbluealliance.org (GitHub Pages con dominio propio; la antigua
`serwii01.github.io/greenandbluealliance/` redirige allí). El README es la guía para humanos.

## Stack
- **Astro 7** estático (`build.format: 'directory'`, `trailingSlash: 'always'`) con `@astrojs/sitemap`.
- **Tailwind 4** por `@tailwindcss/vite`: colores, tipografías y estilos base en `src/styles/global.css`.
- Tipografías Inter y Montserrat de `@fontsource-variable`. Imágenes optimizadas con `sharp`.
- Sin servidor, sin base de datos y sin formularios. En el navegador solo hay JS para el menú móvil
  y para el contador de visitas del pie (Abacus).

## Estructura
- `src/config.ts`: datos de la organización (correo, Teaming, contador, redes, datos registrales, menú).
  Los campos que valen `null` no se muestran; los marcados `PENDIENTE` están por confirmar.
- `src/pages/`: una página por `.astro` (inicio, qué hacemos, metodología, equipo, colabora, contacto,
  aviso legal, privacidad, 404). `robots.txt` se genera en `robots.txt.ts`.
- `src/content/equipo/*.md`: una ficha por persona (esquema en `src/content.config.ts`: tres `pilares`
  exactos, `orden` 1-4 = junta directiva). El nombre del archivo es la URL.
- `src/content/embajadores/*.md`: embajadores del Pacto Europeo por el Clima (mismo esquema que el equipo,
  más `pilaresTitulo` obligatorio y `enlaces` opcionales). Páginas en `src/pages/embajadores/`.
- `src/components/`, `src/layouts/Base.astro`, `src/lib/` (`url.ts` para rutas internas, `iconos.ts`).
- `scripts/brand-assets.mjs`: regenera el logo, los favicons y `public/og.jpg` a partir de `src/assets/logo/_origen.jpg`.
- `docs/`: presentación corporativa y documento con los textos originales (fuente del contenido).

## Comandos
```bash
npm install
npm run dev      # http://localhost:4321 (launch.json: greenandblue-dev)
npm run build    # dist/
npm run preview
npm run check    # astro check (tipos)
```

## Despliegue
- `.github/workflows/deploy.yml` construye y publica en cada push a `main`. Se detiene si la ejecución
  no es la punta de `main`, para que un «Re-run» antiguo no pise el sitio. Para republicar, usa **Run workflow**.
- El dominio y la ruta base solo están en `astro.config.mjs` (`site`, `base: '/'`). El workflow no los toca.

## Convenciones
- Textos de la web y commits en castellano. Los commits describen el efecto en la web.
- Los comentarios del código, en castellano, explican el porqué.
- Rutas internas siempre con `url()` de `src/lib/url.ts` o `import.meta.env.BASE_URL`.

> El estado del trabajo (qué se hizo, qué falta) está en `STATUS.md`. Actualízalo al terminar cada tarea.
