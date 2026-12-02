@AGENTS.md

# Pacandé — mapa del proyecto

Mapa de referencia para agentes. El detalle vive en `docs/` (enlazado en cada
sección); aquí va lo que hace falta para orientarse sin releer el repo ni el
`git log`. Todo en español: código de dominio, textos, commits y documentos.

## Propósito y negocio

Tienda en línea de un **proyecto académico abierto (MIT)** de Manuel, reescrita
en Next.js a partir de una versión JavaScript (React + Express + MongoDB, 2025).
Vende ropa, tecnología, hogar y «variedad» (~100 productos de ejemplo) a
compradores en Colombia: precios en COP, con monedas de **vista** opcionales
que nunca cambian lo que se cobra.

- **Comprador**: catálogo con filtros y búsqueda, ficha con reseñas, favoritos,
  carrito (también de invitado, se fusiona al entrar), cupones, direcciones,
  pago **simulado** (`payment.service.ts`, interfaz `PaymentProvider`) y
  seguimiento de pedidos.
- **Asistente de compras accesible** (personas con discapacidad visual o
  motriz, mayores): voz, texto y foto. Con `ANTHROPIC_API_KEY` usa Claude; sin
  ella, búsqueda gratuita en el navegador (palabras + MobileNet/TF.js).
- **Administración** (`/admin`): productos, categorías, pedidos y envíos,
  usuarios y roles, cupones, reseñas, stock inteligente.
- Despliegue gratuito: Vercel Hobby + Neon + Vercel Blob (`docs/DESPLIEGUE.md`).
  Pendiente por costo, no por código: IA en producción, cobros reales, correos
  y dominio (`docs/QUE-INCLUYE.md`).

## Stack (versiones instaladas, verificadas el 1-dic-2026)

| Pieza                     | Versión                                  | Nota                                                                                      |
| ------------------------- | ---------------------------------------- | ----------------------------------------------------------------------------------------- |
| Node                      | 24 (`.nvmrc`)                            |                                                                                           |
| Next.js                   | 16.3.2                                   | App Router, Server Actions, `src/proxy.ts` (antes middleware). Ver bloque de `AGENTS.md`. |
| React                     | 19.2.8                                   |                                                                                           |
| TypeScript                | 5.9.3                                    | estricto                                                                                  |
| Tailwind CSS              | 4.3.3                                    | config en CSS (`@theme`), sin `tailwind.config`                                           |
| shadcn                    | 4.18.0                                   | sobre **Base UI** `@base-ui/react` 1.7.0, no Radix                                        |
| Prisma                    | 7.9.1                                    | `@prisma/adapter-pg`, cliente generado en `src/generated/`                                |
| PostgreSQL                | 16 (docker-compose) / Neon en producción |                                                                                           |
| Auth.js                   | `next-auth` 5.0.0-beta.32                | credenciales, sesión JWT, roles                                                           |
| Zod                       | 4.4.3                                    | `src/lib/validations/`                                                                    |
| Anthropic SDK             | 1.14.0                                   | modelo `claude-opus-5-5` en `asistente.service.ts`                                        |
| TensorFlow.js / MobileNet | 4.22.0 / 2.1.1                           | servidos desde `public/vendor/` (ignorado en git, lo copia `postinstall`)                 |
| Vercel Blob               | 2.9.0                                    | avatares e imágenes subidas (`storage.service.ts`)                                        |
| Vitest / Playwright       | 4.1.11 / 1.62.1                          | + `@axe-core/playwright`                                                                  |
| ESLint                    | 9.39.5                                   | `eslint-config-next` 16.3.2; Prettier + plugin de Tailwind                                |

Antes de usar una API de cualquiera de estas, confirmarla en la versión
instalada (`node_modules/next/dist/docs/`, `context7`).

## Rutas críticas

```
src/proxy.ts                 Puerta por ruta (Edge): /admin, /cuenta, /checkout.
                             No llega a Prisma; cada acción admin revalida el rol
                             en servidor con lib/auth/guards.ts.
src/app/(storefront)/        Tienda: portada, categoria/[slug], producto/[slug],
                             buscar, ofertas, carrito, checkout (+ confirmacion/
                             [orderNumber]), cuenta (pedidos, direcciones,
                             favoritos, password), login, registro, ayuda,
                             contacto, privacidad, terminos. Su layout monta el
                             asistente.
src/app/(admin)/admin/       Panel: productos, categorias, pedidos, usuarios,
                             cupones, resenas. Su layout exige ADMIN/SUPERADMIN.
src/app/api/                 Solo auth/ (Auth.js) y health/. No hay API REST:
                             las mutaciones son Server Actions.
src/actions/*.actions.ts     Server Actions (validan con Zod, llaman servicios).
src/lib/services/*.service.ts  ÚNICA capa que toca Prisma. Pedidos, stock,
                             carrito, pago simulado, cupones, tasas de cambio,
                             asistente.
src/lib/config/site.config.ts  Identidad de la tienda (nombre, moneda, locale,
                             monedas de vista).
prisma/schema.prisma         User, Category, Product, Cart/CartItem, Order/
                             OrderItem, OrderCounter, Shipment, Review, Coupon,
                             WishlistItem, Address.
```

**Regla de capas** (la vigila `npm run audit:repo`): ni páginas ni acciones
llaman a Prisma; todo pasa por `lib/services`. Precios, stock y totales se
recalculan siempre en servidor; el carrito no reserva inventario. Detalle en
`docs/ARQUITECTURA.md`.

Piezas de negocio que conviene conocer antes de tocarlas:

- Checkout: `order.service.ts` (`checkout`) reserva stock con UPDATE
  condicional, congela precios y cupón, numera `PCD-AAAAMMDD-NNNN` y devuelve el
  stock si el pago se rechaza. `contra_entrega` se aprueba sin cobro.
- Moneda de vista: cookie `moneda_vista` + `exchange-rate.service.ts` (API
  externa, caché 1 h, tasas de respaldo). Solo afecta a lo que se muestra.
- Stock inteligente: `stock.service.ts` + `lib/utils/stock.ts` (mínimo 5
  unidades, 14 días de cobertura).
- Límite de peticiones: `lib/rate-limit.ts` guarda contadores **en memoria**;
  en Vercel cada instancia cuenta por su lado.
- Imágenes: Vercel Blob si hay `BLOB_READ_WRITE_TOKEN`; si no, `public/uploads/`.

## Estilos y tokens

`src/app/globals.css` (Tailwind 4 + `tw-animate-css` + `shadcn/tailwind.css`).
Identidad heredada de la versión JavaScript: **rojo y negro sobre blanco,
fuente del sistema** (Segoe UI / San Francisco; no se descarga ninguna).

| Token                            | Valor              | Uso                                                     |
| -------------------------------- | ------------------ | ------------------------------------------------------- |
| `--color-brand`                  | `#ff0000`          | acentos sobre negro (5,3:1). Sobre blanco no llega a AA |
| `--color-brand-dark`             | `#cc0000`          |                                                         |
| `--primary`                      | `#e00000`          | botones con texto blanco (AA sobre blanco)              |
| `--ring`                         | `#ff0000`          | foco                                                    |
| `--foreground`                   | `#333333`          | texto                                                   |
| `--radius`                       | `0.3125rem` (5 px) | escala `--radius-sm…4xl` derivada                       |
| `--font-sans` = `--font-heading` | pila del sistema   |                                                         |

El resto (`--secondary`, `--muted`, `--border`, `--chart-*`, `--sidebar-*`) son
grises por defecto de shadcn; el modo oscuro existe pero no se usa en la
tienda. Animaciones propias: `rebote`, `pulso`, `aparecer`.

Componentes: `src/components/ui/` (shadcn sobre Base UI), `shared/` (cabecera,
pie, tarjetas, asistente), `forms/`, `admin/`. Para cambiar la marca:
`site.config.ts` + `--primary` (`docs/PERSONALIZACION.md`). Interfaces nuevas:
skill `diseno-con-direccion`.

## Comandos

| Tarea                                  | Comando                                                                                     |
| -------------------------------------- | ------------------------------------------------------------------------------------------- |
| Desarrollo                             | `npm run dev`                                                                               |
| Base local                             | `docker compose up -d` (Postgres 16). El `.env` puede apuntar a otro puerto: no asumir 5432 |
| Migrar / sembrar / explorar            | `npm run db:migrate` · `npm run db:seed` · `npm run db:studio`                              |
| Calidad                                | `npm run lint` · `npm run typecheck` · `npm run format:check`                               |
| Unitarias (Postgres real, `.env.test`) | `npm test`                                                                                  |
| E2E                                    | `npm run e2e` (Playwright, levanta la app)                                                  |
| Auditorías del repo                    | `npm run audit` (capas, gobernanza, código muerto) · `npm run audit:bundle` tras `build`    |
| Producción (Vercel)                    | `npm run vercel-build` = migrate deploy + seed + build                                      |

CI (`.github/workflows/`): `ci.yml` (migraciones, lint, typecheck, auditorías,
unitarias, seed, build, presupuesto de paquete) y `e2e.yml` (Playwright).
Commits convencionales en español (commitlint + husky + lint-staged).

**Al terminar**: detener `next dev`, Playwright y el contenedor de Postgres que
se haya levantado (`docker compose stop`). El servicio tiene
`restart: unless-stopped`: si no se detiene, vuelve con Docker.

## Historia y decisiones

Las decisiones técnicas numeradas (1–17), con lo descartado y cuándo
cambiarían, están en `docs/DECISIONES.md`; el registro de cambios en
`CHANGELOG.md`. Resumen para no releer el `git log`:

- **2025-05 · Versión JavaScript original** (`pacande-full-main/`: React +
  Express + MongoDB). Origen de la identidad visual rojo/negro.
- **2026-08-21/23 · Reescritura como plantilla comercial.** Next.js + Prisma +
  Postgres + Auth.js; se borra el código legado. Decisiones: App Router en vez
  de front/back separados, Postgres en vez de Mongo, Server Actions en vez de
  API, pago simulado tras `PaymentProvider`, pruebas contra Postgres real.
  Tres rondas de auditoría (seguridad, capa de producción, gobernanza,
  accesibilidad WCAG 2.1 AA, presupuesto de paquete en CI). El repo se audita
  a sí mismo con `scripts/audit-*.mjs`.
- **2026-11-24/25 · Vuelta a la identidad original.** Descuentos por producto,
  moneda de vista y carrusel; todas las pantallas recuperan el estilo de la
  versión JavaScript (fuente del sistema, `#ff0000` + negro).
- **2026-11-26 · Proyecto académico abierto.** Licencia comercial → MIT
  (decisión 15); despliegue en Vercel. PR #18–#28 sobre `main`: botones y
  cabecera del original, contraste AA en rojos (`--primary #e00000`), banners
  a todo el ancho, stock inteligente, panel con el estilo de la tienda.
- **2026-11-26 · Asistente de compras** (nació en la rama `innovacion`,
  entró a `main` por squash en el PR #29, `fb07a3f`): asistente con Claude
  (decisión 16: una llamada con el catálogo entero en caché, sin agente ni
  vectores) y modo gratuito en el navegador (decisión 17: voz → palabras,
  foto → MobileNet). Desde #29 el árbol de `main` es idéntico a la punta de
  `innovacion`: esa rama ya no aporta nada propio.
- **2026-12-01 · Este mapa.** `CLAUDE.md` pasa de importar solo `AGENTS.md` a
  ser el mapa del proyecto. `AGENTS.md` queda con el bloque que regenera
  `next dev` y un puntero para agentes que no leen `CLAUDE.md`. Ambos dejan de
  estar en `.gitignore` (desde el 21-ago se ignoraban como «documentación de
  terceros»; `next dev` solo reescribe el bloque marcado, así que no ensucia
  el árbol).

Toda decisión nueva importante se añade aquí (una línea) y, si es de
arquitectura, como punto nuevo de `docs/DECISIONES.md`.

## Deuda conocida (auditoría del 1-dic-2026)

Antes de tocar estas zonas, saber que ya están identificadas:

- **Toda la tienda es dinámica.** `shared/navbar.tsx` llama a `auth()`, al
  carrito (cookies) y a la moneda de vista en cada render, y el layout de
  `(storefront)` la monta: ninguna página se prerenderiza ni usa caché de
  Next. La portada hace 4–5 consultas, con `listCategoriesForNav()` repetida
  (página + cabecera, sin `cache()`).
- **Límite de peticiones en memoria** (`lib/rate-limit.ts`): en Vercel cada
  instancia cuenta por su lado. Es el único freno del asistente con Claude
  (20 consultas / 10 min por IP): no hay tope de gasto. `catalogoBusquedaAction`
  (catálogo entero para la búsqueda gratuita) no tiene límite ni sesión.
- **El catálogo entero viaja en cada consulta** al modelo y al navegador, y la
  búsqueda por foto descarga todas las imágenes para sacar huellas. Sirve con
  ~100 productos; no escala a miles.
- **Visual:** los tres banners de portada (`public/images/brand/inicio-*.jpg`)
  traen el texto horneado (incluido un «HASTA 40%» que no sale de la base);
  hay más de 50 colores hex sueltos en clases (`asistente.tsx`,
  `product-card.tsx`, `ofertas`, `cuenta/pedidos`…) fuera de los tokens; y
  quedan grises y modo oscuro por defecto de shadcn sin identidad propia.

## Ramas y copias de trabajo

Un solo repositorio (`ByManu3l/PACANDE`) con dos copias en
`Downloads/PACANDE-main/`: `PACANDE-github` (rama `main`) y
`PACANDE-innovacion` (creada para la rama `innovacion`, hoy ya contenida en
`main` por #29). No son proyectos distintos: `git worktree list` muestra
ambas. Cada sesión trabaja en su propio worktree; las ramas `claude/*` del
remoto son PR ya fusionados.
