# Landing PragmaDev

Página pública de PragmaDev (pragmadev.com.mx). Qué hace: `PRD.md`. En qué vamos: `BACKLOG.md`. Dónde está cada cosa: `README.md`.

## Stack
Astro estático + GSAP, en Cloudflare Pages (proyecto `pragmadev-web`). Formulario de contacto: `functions/api/contacto.ts` (Pages Function con Resend).
Textos de servicios, correo y enlaces de WhatsApp en `src/data/site.ts`. Logo y favicons limpios en `brand/`.

## Comandos
- `npm run dev` (http://localhost:4321) y `npm run build` (genera `dist/`).
- La CSP solo existe en el build: pruébala con `npm run build && npx wrangler pages dev dist`.

## Reglas
- Cada push a `main` se publica solo.
- `RESEND_API_KEY` vive en Cloudflare y la escribe el usuario. Variables públicas en `.env.example`; no leas ni edites `.env`.
- Diseño: que no parezca hecho con IA (skill taste-skill). Animaciones con propósito y respetando `prefers-reduced-motion`.
- Solución mínima que resuelva todo (ponytail): reutiliza lo que ya existe antes de agregar código o dependencias.
