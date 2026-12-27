# KNEKRO — Propuesta conceptual en Astro

Landing inmersiva de una sola página para presentar una dirección creativa a Knekro.

La experiencia principal es un **zoom cinematográfico controlado por scroll**: la fotografía empieza como una tarjeta, se expande hasta ocupar toda la pantalla y sigue acercándose mientras aparecen capítulos de su trayectoria (2000, 2012, 2017, KOI/LEC y hoy).

## Desarrollo

```bash
npm install
npm run dev
```

## Producción

```bash
npm run build
npm run preview
```

El resultado estático queda en `dist/` y puede desplegarse en Vercel, Netlify, Cloudflare Pages o cualquier hosting estático.

## Despliegue en Cloudflare Workers 

Este proyecto genera un sitio estático en `dist/`. La configuración `wrangler.jsonc` le indica a Wrangler que publique ese directorio como assets estáticos, sin necesitar el adaptador SSR de Astro.

En **Workers & Pages → knekro-astro-v2 → Settings → Builds**, configura:

- Build command: `npm run build`
- Deploy command: `npx wrangler deploy`
- Version command: déjalo vacío o en su valor predeterminado
- Root directory: `.` (la raíz del repositorio, no `dist`)

Después del despliegue, añade `knekro.kuroshitec.com` en la configuración del Worker, en **Domains & Routes**. La zona DNS `kuroshitec.com` debe estar activa en la misma cuenta Cloudflare.

## Alternativa: Cloudflare Pages

El repositorio puede ser público porque este proyecto no contiene claves, servicios privados ni variables de entorno.

1. Crea un proyecto de Pages en Cloudflare y conéctalo al repositorio público de GitHub.
2. En Cloudflare, abre **Workers & Pages → Create application → Pages → Import a repository**.
3. Selecciona el repositorio y configura:
   - Framework preset: `Astro`
   - Build command: `npm run build`
   - Build output directory: `dist`
   - Node.js version: `22.23.4`
4. En el despliegue, abre **Custom domains** y añade `knekro.kuroshitec.com`.
5. Cloudflare debe crear o validar el registro DNS correspondiente dentro de la zona `kuroshitec.com`.

La preview queda indexable por buscadores. Si se aprueba la propuesta para publicarla en otro dominio, actualiza los metadatos SEO y la URL canonical antes del cambio.

## Notas

- Propuesta conceptual no oficial.
- Foto pública de Esportmaniacos, recortada y reescalada para el zoom; versión v2 con imagen de set profesional estilo broadcast/KOI.
- Cifras y afirmaciones revisadas el 22 de diciembre de 2026; ver `CLAIMS.md`.
- Siguientes fases posibles: estado en directo de Twitch, calendario, últimos vídeos/clips, kit para marcas, tienda y analítica.
