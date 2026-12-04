# Ticketera Kenshukan

MVP para la venta y el control de entradas de torneos de karate, en un único proyecto Next.js con PostgreSQL.

El público compra entradas sin crear cuenta y paga con Mercado Pago Checkout Pro. Cada entrada se emite con número, QR y PDF, y se envía por correo. En el ingreso, los controladores las validan con el escáner móvil o por búsqueda manual. El equipo administra torneos, ventas, pagos, entradas, usuarios y reportes desde `/admin`.

## Estado

| Fase | Alcance                                                                           | Estado                                                                                                        |
| ---- | --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| 1–2  | Base responsive, PostgreSQL/Prisma, autenticación, roles, torneos y controladores | Implementada y verificada                                                                                     |
| 3    | Venta pública, órdenes y reservas                                                 | Implementada y verificada                                                                                     |
| 4    | Pagos con Mercado Pago, webhook y conciliación                                    | Implementada y verificada con proveedor simulado                                                              |
| 5    | Entradas numeradas, QR, PDF y correo con reintentos                               | Implementada; migración y pruebas automatizadas confirmadas. Falta revisar visualmente los PDF                |
| 6    | Escáner móvil, búsqueda manual y check-in atómico                                 | Implementada; pruebas automatizadas confirmadas. Falta probar la cámara en un teléfono (HTTPS)                |
| 7    | Métricas, búsqueda de ventas, CSV, auditoría, emisión y anulación manual          | Implementada sin migración; lint, tipos, build y formato pasan. Faltan pruebas de regresión y revisión manual |

Detalle en [verificación](docs/verification.md) y en la documentación de cada fase:
[requisitos](docs/mvp-spec.md) · [fase 2](docs/phase-2.md) · [fase 3](docs/phase-3.md) · [fase 4](docs/phase-4.md) · [fase 5](docs/phase-5.md) · [fase 6](docs/phase-6.md) · [fase 7](docs/phase-7.md) · [checklists](docs/checklists.md)

## Rutas principales

| Ruta                          | Uso                                                                            |
| ----------------------------- | ------------------------------------------------------------------------------ |
| `/`, `/eventos/[slug]`        | Portada y página pública de cada torneo                                        |
| `/checkout/[token]`           | Resumen de la orden y pago (la compra se inicia desde la página del torneo)    |
| `/entrada/[token]`            | Entrada pública con estado actual y QR                                         |
| `/auth/login`                 | Acceso del equipo                                                              |
| `/admin`                      | Panel (ADMIN): torneos, ventas, pagos, entradas, reportes, usuarios, auditoría |
| `/scanner`                    | Control de acceso (ADMIN y CONTROLLER)                                         |
| `/api/payments/webhook`       | Notificaciones de Mercado Pago (firma HMAC)                                    |
| `/api/payments/reconcile`     | Conciliación programada (`Authorization: Bearer CRON_SECRET`)                  |
| `/api/notifications/dispatch` | Envío y reintento de correos programado (`Authorization: Bearer CRON_SECRET`)  |
| `/api/tickets/[token]/pdf`    | PDF de la entrada                                                              |
| `/api/admin/exports`          | Exportaciones CSV (ADMIN)                                                      |

## Estructura

```text
prisma/            Esquema, migraciones y seed
scripts/           Preparación local, clave de entradas y base de pruebas
src/app/           Páginas y rutas API (App Router)
src/components/    Componentes de interfaz
src/emails/        Plantillas de correo
src/lib/           Utilidades compartidas: auth, seguridad, dinero, fechas, Prisma
src/modules/       Lógica de dominio: events, ticket-types, orders, payments, tickets, check-ins, notifications, reports, users
tests/             Pruebas Vitest (unitarias e integración) y Playwright (tests/e2e)
docs/              Especificación, decisiones y guías por fase
```

## Instalación local

Requisitos: Node.js >= 20.19, pnpm 10 y Docker Desktop iniciado (o un PostgreSQL propio).

```sh
pnpm install --frozen-lockfile
pnpm local:setup
docker compose up -d --wait
pnpm db:generate
pnpm db:deploy
pnpm db:seed
pnpm dev
```

Abrir http://localhost:3000. El acceso del equipo está en `/auth/login` y el panel en `/admin`.

- `local:setup` genera `.env` con conexiones locales y claves aleatorias (incluida `TICKET_ENCRYPTION_KEY`); no sobrescribe archivos existentes. Las credenciales iniciales están en ADMIN_EMAIL y ADMIN_PASSWORD de ese archivo. Nunca subir `.env` a Git.
- En una instalación anterior a la fase 5, `pnpm tickets:setup` agrega `TICKET_ENCRYPTION_KEY` sin imprimirla y conserva una clave válida existente. Respaldarla: cambiarla impide recuperar los enlaces de entradas ya emitidas.
- El seed es idempotente: no cambia la contraseña ni el rol de una cuenta existente. Crea además un torneo de ejemplo en borrador, con entradas inactivas.
- PostgreSQL local escucha sólo en `127.0.0.1:54329`. `docker compose stop` detiene la base sin borrar el volumen.

Para usar Neon u otro PostgreSQL, copiar `.env.example` a `.env` y completarlo. Mantener TLS verificado; DATABASE_URL puede ser agrupada y DIRECT_URL debe ser directa para migraciones.

## Variables de entorno

| Variable                                                 | Uso                                                                     |
| -------------------------------------------------------- | ----------------------------------------------------------------------- |
| `DATABASE_URL`, `DIRECT_URL`                             | Conexión de la app y conexión directa para migraciones                  |
| `APP_URL`                                                | URL pública; HTTPS fuera de localhost (obligatorio para pagos y cámara) |
| `DEFAULT_TIMEZONE`                                       | Zona IANA por defecto (`America/Argentina/Buenos_Aires`)                |
| `AUTH_SECRET`                                            | Secreto aleatorio de sesiones, mínimo 32 caracteres                     |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD`                          | Administrador inicial creado por el seed                                |
| `MERCADOPAGO_ACCESS_TOKEN`, `MERCADOPAGO_WEBHOOK_SECRET` | Credenciales de Mercado Pago                                            |
| `MERCADOPAGO_COLLECTOR_ID`, `MERCADOPAGO_MODE`           | Cuenta vendedora y modo explícito `test` o `live`                       |
| `CRON_SECRET`                                            | Protege conciliación y despacho de correos, mínimo 32 caracteres        |
| `RESEND_API_KEY`, `EMAIL_FROM`                           | Envío de entradas por correo desde un dominio verificado                |
| `TICKET_ENCRYPTION_KEY`                                  | 32 bytes en hexadecimal para cifrar tokens de entradas                  |
| `POSTGRES_PASSWORD`                                      | Sólo para el PostgreSQL de `compose.yaml`                               |
| `TEST_DATABASE_URL`                                      | Sólo pruebas: base separada, nunca datos productivos                    |

Ninguna de estas variables debe exponerse como `NEXT_PUBLIC_*`.

## Comandos

| Comando                                   | Descripción                                       |
| ----------------------------------------- | ------------------------------------------------- |
| `pnpm dev` / `pnpm build` / `pnpm start`  | Desarrollo, compilación y servidor de producción  |
| `pnpm lint` / `pnpm typecheck`            | ESLint sin advertencias y TypeScript estricto     |
| `pnpm format` / `pnpm format:check`       | Prettier                                          |
| `pnpm test`                               | Vitest                                            |
| `pnpm test:db`                            | Prepara la base local de pruebas `ticketera_test` |
| `pnpm test:e2e`                           | Playwright                                        |
| `pnpm db:generate` / `pnpm db:validate`   | Cliente y validación de Prisma                    |
| `pnpm db:migrate` / `pnpm db:deploy`      | Migraciones en desarrollo / despliegue            |
| `pnpm db:seed`                            | Administrador inicial y torneo de ejemplo         |
| `pnpm local:setup` / `pnpm tickets:setup` | Generación de `.env` y de la clave de entradas    |

## Pruebas

Verificación estándar:

```sh
pnpm lint
pnpm typecheck
pnpm test
pnpm build
pnpm format:check
```

Con PostgreSQL local aislado y navegador:

```sh
pnpm test:db
pnpm test
pnpm build
pnpm exec playwright install chromium
```

```powershell
$env:E2E_DATABASE = '1'
pnpm test:e2e
```

En shell POSIX: `E2E_DATABASE=1 pnpm test:e2e`.

El preparador crea únicamente `ticketera_test` en el PostgreSQL local; nunca usa datos de producción. Playwright usa esa base y un servidor propio en el puerto 3107, y los recorridos autenticados cubren 360, 390, 768, 1024 y 1440 px. Sin TEST_DATABASE_URL se omiten las pruebas de integración y sin E2E_DATABASE los recorridos autenticados, indicando el motivo. Ver [detalle de pruebas y cuentas de test](docs/phase-2.md).

## Stack y decisiones

- Next.js 16 (App Router), React 19, TypeScript estricto, Tailwind 4 y componentes base compatibles con shadcn/ui.
- PostgreSQL 17, Prisma 7 y adaptador pg; conexión exclusivamente desde el servidor.
- Auth.js Credentials v5 (beta fijada), sesiones cifradas y scrypt para contraseñas.
- Roles ADMIN y CONTROLLER comprobados en páginas y servicios. Desactivar un usuario o cambiar su contraseña revoca sus sesiones.
- Rate limiting atómico en PostgreSQL, verificación de origen/CSRF, cookies seguras, CSP con nonce y errores sin información interna.
- Importes enteros en centavos (ARS); fechas en UTC con zona IANA por torneo.
- Transacciones serializables, detección de ediciones obsoletas y auditoría transaccional.
- Stock vendido y reservado separados, con restricción SQL que impide superar la disponibilidad.
- Pagos confirmados por firma, consulta directa al proveedor e idempotencia transaccional; nunca por los parámetros de la página de retorno. Los datos de tarjeta no pasan por esta aplicación.
- QR con hash para búsqueda y token cifrado recuperable para reimpresión; una única aceptación por entrada, incluso ante lecturas simultáneas.
- PDF con pdf-lib, QR con qrcode y correos con React Email y Resend.

Las reservas sin intento de pago vencen y se liberan al consultarlas; las demás se liberan sólo tras conciliar con el proveedor. Los pagos tardíos sin capacidad quedan en revisión, sin sobreventa. Hay un único pago aplicado por orden; los duplicados se registran para revisión manual. La anulación manual bloquea el acceso pero no procesa devoluciones ni libera stock.

## Servicios externos

- **Mercado Pago:** configurar credenciales, cuenta vendedora, modo, webhook HTTPS y conciliación programada según la [guía de pagos](docs/phase-4.md). Ensayar con cuentas de prueba antes de activar ventas.
- **Resend:** verificar dominio y DNS, configurar `RESEND_API_KEY`, `EMAIL_FROM` y el programador de `/api/notifications/dispatch` según la [guía de entradas](docs/phase-5.md). Aún no se enviaron correos reales; sin configuración, los envíos quedan pendientes y las entradas siguen descargables.

## Despliegue en Vercel

1. Conectar el repositorio con el preset Next.js.
2. Configurar PostgreSQL administrado y variables por ambiente, con previews separados de producción.
3. Ejecutar `pnpm db:deploy` y el seed inicial desde un entorno seguro; no migrar en cada build de preview.
4. Instalación: `pnpm install --frozen-lockfile`. Compilación: `pnpm build`.
5. Configurar APP_URL HTTPS del dominio, AUTH_SECRET y TICKET_ENCRYPTION_KEY aleatorios (respaldando esta última).
6. Configurar el webhook de Mercado Pago y programadores que llamen a `/api/payments/reconcile` y `/api/notifications/dispatch` con CRON_SECRET.
7. Completar el [checklist](docs/checklists.md) antes de operar como ticketera.

## Pendiente antes de ventas reales

- Ejecutar las pruebas unitarias y E2E de regresión de la fase 7 y sus casos manuales ([fase 7](docs/phase-7.md)).
- Revisar visualmente los PDF y probar la cámara en un teléfono con HTTPS.
- Ensayo de Mercado Pago con cuentas de prueba, credenciales y webhook productivos.
- Remitente verificado en Resend, programadores, copias de seguridad y despliegue.

Fuera del MVP: modo offline, apps nativas, asientos, cupones, facturación, WhatsApp, multiempresa, pagos divididos, productos, inscripción de competidores y reintegros automáticos.
