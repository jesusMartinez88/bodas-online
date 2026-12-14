# Tu Boda Online

> **Invitaciones de boda digitales** con confirmación de asistencia (RSVP), organizador visual de mesas y playlist colaborativa. Pago único de 59 €, sin suscripciones.

🌐 **Web:** https://tubodaonline.onrender.com/

- [Crear mi invitación de boda online](https://tubodaonline.onrender.com/)
- [Invitación de demostración — Judith y Jesús](https://tubodaonline.onrender.com/judith-jesus)
- [Invitación de demostración — Helena y Juan](https://tubodaonline.onrender.com/helena-juan)
- [Contacto y soporte por WhatsApp](https://tubodaonline.onrender.com/contacto)

---

## Qué es

**Tu Boda Online** es una plataforma para crear la invitación de boda de tu
pareja como una web interactiva en lugar de un PDF que nadie abre. El invitado
entra desde el enlace que compártiste por WhatsApp, confirma su asistencia en
segundos y puede consultar el cronograma, el mapa del evento, la galería y la
playlist compartida.

La pareja, por su parte, gestiona todo desde un panel privado: lista de
invitados, distribución de mesas, control de alergias, regalos, contactos y
estadísticas de confirmación.

**Público objetivo:** parejas que organizan su boda y sus invitados.
**Idioma:** español.

## Funcionalidades

- Invitación web personalizada para cada pareja (plantilla y contenido propios).
- Confirmación de asistencia (RSVP) en tiempo real con control de alergias.
- Organizador visual de mesas y gestión de contactos.
- Cronograma del día de la boda, calendario del evento y sección de regalos.
- Ubicación del evento con mapa (OpenStreetMap + Leaflet).
- Galería de fotos y playlist compartida con reproductor de música.
- Panel privado para los novios, con control de pagos.
- Invitaciones públicas por URL (`/<slug>`) listas para compartir en WhatsApp.

## Stack

- **Angular 22** — standalone components, signals, `OnPush`, renderizado en
  servidor y prerender de las rutas públicas (`/`, `/login`, `/register`,
  `/contacto`).
- **Express** (`server.ts`) — servidor SSR incluido en el repo.
- **Stripe** — pago único del plan de pareja.
- **Leaflet / OpenStreetMap**, **AOS**, **GSAP**, **Tailwind**.
- **Vitest** — tests unitarios y de cabeceras de seguridad.

## Desarrollo local

```bash
pnpm install
pnpm start   # ng serve --configuration production → http://localhost:4200
pnpm dev     # ng serve --configuration development
```

## Build, tests y lint

```bash
pnpm build         # → dist/tu-boda-online/{browser,server}
pnpm test          # suite completa (Vitest)
pnpm lint          # ESLint + @angular-eslint
pnpm test:security # cabeceras de seguridad y auth
```

## Despliegue

Static Site en **Render**. [`render.yaml`](./render.yaml) es la fuente de verdad
de la configuración: reglas de reescritura (incluido el catch-all del SPA),
cabeceras de seguridad y CSP. La especificación está en
[`SECURITY.md`](./SECURITY.md), que incluye los comandos de verificación
post-despliegue.

El `backend` (Node + Express + PostgreSQL) vive en un repositorio aparte.

## Estructura

```
src/app/components/     # landing, invitaciones, panel, páginas de auth
src/app/services/       # SEO, auth, pagos, invitaciones, etc.
src/app/app.config.server.ts   # rutas prerenderizadas vs CSR
public/                 # assets estáticos, robots.txt, sitemap.xml, llms.txt
scripts/                # utilidades (crear invitaciones, sincronizar versión)
```

## SEO

Cada ruta declara su propio `<title>`, `description`, `canonical` y `robots` a
través de `SeoService`. El `index.html` estático arranca en `noindex` (el
HTML se sirve para cualquier ruta del SPA) y solo las páginas públicas lo
declaran como `index, follow`. Esto evita el *soft 404*: un espacio infinito de
URLs inventadas duplicando la landing e indexables por Google.
