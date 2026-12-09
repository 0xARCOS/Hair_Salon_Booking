# Irene Hair Salon Guadalajara

Web pública y agenda privada (PWA) para una peluquería, en un monorepo Next.js + Supabase pensado para reutilizarse como plantilla con otras clientas.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Turborepo](https://img.shields.io/badge/Turborepo-EF4444?style=for-the-badge&logo=turborepo&logoColor=white)
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)

Monorepo con dos aplicaciones Next.js independientes:

- **`apps/web`** — sitio público: precios y servicios (desde Supabase), ubicación,
  reseñas y un CTA para reservar por llamada o WhatsApp. Sin login, sin reserva
  online: las clientas siempre reservan por teléfono.
- **`apps/agenda`** — agenda privada de la dueña/staff (PWA instalable en el
  móvil), protegida con login. Gestión de citas, ficha de clientas y un botón
  de recordatorio manual por WhatsApp (`wa.me`, sin API de pago).

Ambas apps comparten el cliente de Supabase y los tipos de la base de datos
vía `packages/supabase`.

## Stack

- Next.js 15 (App Router) + React 19 + TypeScript
- Tailwind CSS
- Supabase (Postgres + Auth + Row Level Security)
- Turborepo (workspaces npm)
- Dexie (IndexedDB) para las fichas offline-first
- Vitest para los tests de la agenda
- Deploy: 2 sitios Netlify separados apuntando a este mismo repo

## Estructura

```
.
├── apps/
│   ├── web/          # sitio público (landing, privacidad, sitemap, robots)
│   └── agenda/       # agenda privada del staff (PWA con login)
├── packages/
│   └── supabase/     # cliente de Supabase (browser/server/middleware) y tipos de la BD
├── supabase/         # migraciones, seed, parches y tests SQL
├── scripts/          # new-client.mjs (alta de clienta nueva) y session-check.sh
├── docs/             # DESIGN.md (identidad visual) y TEMPLATE.md (uso como plantilla)
└── turbo.json
```

## Desarrollo local

```bash
npm install

# Copia el .env.example de cada app a .env.local y añade tus claves de Supabase
cp apps/web/.env.example apps/web/.env.local
cp apps/agenda/.env.example apps/agenda/.env.local

npm run dev:web      # http://localhost:3000
npm run dev:agenda   # http://localhost:3000 (puerto distinto si corres ambas a la vez)
```

## Base de datos

1. En el SQL Editor de Supabase, ejecuta en orden los archivos de
   `supabase/migrations/` (ver `supabase/README.md`; crean `services`,
   `clients`, `appointments`, RLS y la función `complete_appointment`).
2. Ejecuta `supabase/seed.sql` para cargar servicios de ejemplo.
3. Crea manualmente en **Authentication** las cuentas del staff que usarán
   `apps/agenda` — no hay auto-registro; cualquier cuenta autenticada de ese
   proyecto Supabase puede administrar la agenda.

## Fichas de cliente (offline-first)

Además de los datos de contacto, `apps/agenda` guarda por cada clienta una
**ficha rica** — alergias/patch-test, preferencias, notas, fórmulas de color y
fotos antes/después. La ficha se escribe primero en el propio dispositivo
(IndexedDB vía Dexie, `apps/agenda/src/lib/local/`) y se sincroniza con
Supabase en segundo plano (`sync.ts`): tablas `client_fichas` y
`client_fotos`, y las fotos en el bucket privado `ficha-fotos` de Storage.
La sincronización es *best-effort*: si no hay conexión, queda pendiente y se
reintenta al volver `online`; los conflictos se resuelven por última escritura
(RPC `upsert_ficha_if_newer`). Así el mismo staff ve la misma ficha desde
cualquier dispositivo y Dexie hace de caché local.

Implicaciones:

- **Copia de seguridad**: desde **Ajustes** se exporta/importa un archivo
  `.json` con todas las fichas y fotos; la app recuerda exportar si pasa más
  de un mes.
- **Instalación como app (PWA)**: la agenda es instalable (manifest + service
  worker). En escritorio, botón «Instalar app» en Ajustes o menú del navegador.
- **Fotos**: se comprimen en el cliente (~1280 px, JPEG) antes de guardarse
  como `Blob`.
- **Cifrado opcional** (Ajustes → «Cifrado de las fichas locales»): los campos
  sensibles (alergias, preferencias, notas, fórmulas y fotos — los pies de
  foto no) se
  cifran con AES-GCM y una clave derivada de una frase de paso (PBKDF2,
  600k iteraciones). La clave vive solo en memoria durante la sesión y nunca
  sale del dispositivo; las copias de seguridad exportadas viajan cifradas y
  se restauran en otro equipo con la misma frase. **Si se olvida la frase, los
  datos cifrados y sus copias son irrecuperables.** Los campos cifrados se
  sincronizan con Supabase ya cifrados.

La identidad visual de ambas apps está documentada en `docs/DESIGN.md`.

## Notas de contenido pendientes

La landing (`apps/web`) tiene datos de contacto/ubicación con placeholders
marcados `TODO` en `apps/web/src/components/landing/LandingClient.tsx`:
teléfono, dirección, embed de Google Maps y reseñas. Reemplázalos con los
datos reales del salón antes de publicar.

## Tests y verificación

```bash
npm run typecheck
npm run lint
npm test               # Vitest (cifrado de fichas, conflictos de sync...)
```

La CI (`.github/workflows/ci.yml`) ejecuta estos pasos y el build en cada PR
y push a `main`.

## Usar el repo como plantilla

El proyecto está pensado para clonarse por cada salón nuevo:
`node scripts/new-client.mjs` reescribe la marca de la agenda y regenera los
iconos, y [`docs/TEMPLATE.md`](docs/TEMPLATE.md) recoge el checklist completo
(Supabase, identidad, contenido de la web, Netlify).

## Build y deploy

```bash
npm run build          # ambas apps
npm run build:web
npm run build:agenda
```

Cada app tiene su propio `netlify.toml` (`base` apuntando a `apps/web` o
`apps/agenda`). En Netlify, crea un sitio por app con ese mismo `Base
directory` y sus propias variables de entorno de Supabase.

## Autor

Ariel Arcos — [@0xARCOS](https://github.com/0xARCOS)
