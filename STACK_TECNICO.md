# Stack Tecnico

## Software SaaS 360 para Hosteleria y Hoteleria

---

## 1. Arquitectura

**Monolito modular** con Next.js. Un solo proyecto con modulos bien separados internamente. Si en el futuro un modulo necesita escalar por separado, se extrae sin reescribir todo.

---

## 2. Stack

| Capa | Tecnologia | Motivo |
|---|---|---|
| Framework | Next.js (App Router) | Fullstack, SSR/SSG, API routes, un solo proyecto |
| Lenguaje | TypeScript | Type safety en todo el proyecto |
| DB | PostgreSQL | Relacional, robusto, multi-tenant con schemas |
| ORM | Prisma o Drizzle | Type-safe, migraciones, compatible con PostgreSQL |
| Auth | Auth.js (NextAuth) | Multi-tenant, roles (superadmin, dueno, cocina, etc.) |
| IA | API de Anthropic (Claude) | Analisis de resenas, chatbot, generacion de contenido, ofertas |
| Pagos | Stripe o Redsys (pendiente decidir) | PCI DSS lo gestiona el proveedor |
| Email | Resend o SendGrid | Ofertas automaticas, transaccionales |
| WhatsApp | Twilio o 360dialog (pendiente decidir) | BSP para WhatsApp Business API |
| Storage | S3 / Cloudflare R2 | Fotos, videos, assets |
| Hosting | Servidor propio (UE) | RGPD compliance, control total |
| Cola de tareas | Inngest o BullMQ | Trabajos pesados de IA en background |
| Tablet | PWA o React Native (pendiente decidir) | Depende del metodo de pago elegido |

---

## 3. Estructura del Proyecto

```
/app
  /(public)                        → Parte publica
    /page.tsx                         Landing
    /pricing/page.tsx                 Planes y precios
    /login/page.tsx                   Login
    /register/page.tsx                Registro

  /(dashboard)                     → Panel del cliente (restaurante/hotel)
    /layout.tsx                       Layout con sidebar, auth check, tenant context
    /page.tsx                         Dashboard principal / resumen
    /resenas/                         Modulo de resenas
      /page.tsx                         Lista de resenas + analisis
      /components/                      Componentes UI del modulo
      /actions.ts                       Server actions
    /reservas/                        Modulo de reservas
      /page.tsx
      /components/
      /actions.ts
    /marketing/                       Modulo de marketing
      /page.tsx
      /components/
      /actions.ts
    /cocina/                          Modulo de cocina
      /page.tsx
      /components/
      /actions.ts
    /pagos/                           Modulo de pagos/facturacion
      /page.tsx
      /components/
      /actions.ts
    /comunicaciones/                  Modulo de email, WhatsApp, chatbots
      /page.tsx
      /components/
      /actions.ts
    /analytics/                       Modulo de metricas
      /page.tsx
      /components/
      /actions.ts
    /encuestas/                       Modulo de encuestas
      /page.tsx
      /components/
      /actions.ts
    /configuracion/                   Config del negocio, perfil, equipo
      /page.tsx
      /components/
      /actions.ts

  /(admin)                         → Panel superadmin (solo nosotros)
    /layout.tsx                       Layout admin, check rol superadmin
    /page.tsx                         Dashboard admin
    /clientes/page.tsx                Gestion de tenants
    /suscripciones/page.tsx           Estado de suscripciones, planes
    /facturacion/page.tsx             Ingresos, MRR, churn
    /uso-ia/page.tsx                  Tokens consumidos por cliente, costes
    /metricas/page.tsx                Metricas globales del SaaS
    /soporte/page.tsx                 Tickets, incidencias
    /configuracion/page.tsx           Planes, precios, limites, feature flags

  /api                             → API routes
    /resenas/
    /reservas/
    /marketing/
    /cocina/
    /pagos/
    /comunicaciones/
    /analytics/
    /encuestas/
    /webhooks/                        Callbacks de Stripe, WhatsApp, Google, etc.

/lib                               → Logica compartida
  /ai/                               Logica de IA por modulo
    /client.ts                          Cliente Anthropic (configuracion comun)
    /resenas.ts                         Prompts y funciones IA para resenas
    /marketing.ts                       Prompts y funciones IA para marketing
    /chatbot.ts                         Prompts y funciones IA para chatbot
    /ofertas.ts                         Prompts y funciones IA para ofertas
  /db/                                Base de datos
    /schema.prisma                      Schema de Prisma (o schema Drizzle)
    /queries/                           Queries reutilizables por modulo
      /resenas.ts
      /reservas.ts
      /cocina.ts
      /pagos.ts
      /...
  /services/                          Logica de negocio (no IA)
    /resenas.ts
    /reservas.ts
    /cocina.ts
    /pagos.ts
    /suscripciones.ts
    /...
  /integrations/                      APIs externas
    /google-business.ts                 Google Business Profile API
    /tripadvisor.ts                     TripAdvisor API
    /booking.ts                         Booking API
    /stripe.ts                          Stripe / pasarela de pagos
    /whatsapp.ts                        WhatsApp Business API
    /social/                            Redes sociales
      /meta.ts                            Facebook + Instagram
      /tiktok.ts
      /youtube.ts
  /auth/                              Configuracion de auth, roles, permisos
  /utils/                             Utilidades generales

/components                        → Componentes UI compartidos
  /ui/                                Botones, inputs, modals, tablas, etc.
  /layout/                            Sidebar, header, navigation
  /charts/                            Graficos para analytics

/middleware.ts                     → Middleware de Next.js (auth, tenant, roles)
```

---

## 4. Logica de IA

Un solo cliente compartido, cada modulo con sus prompts y funciones:

```
/lib/ai/
  client.ts          → Conexion con Anthropic (API key, config)
  resenas.ts         → analizarResena(), generarRespuesta()
  marketing.ts       → generarPostInstagram(), optimizarTexto(), generarDescripcion()
  chatbot.ts         → responderCliente()
  ofertas.ts         → sugerirOferta(), calcularRentabilidad()
```

Cada funcion de IA recibe datos y devuelve resultados estructurados. Los prompts estan dentro de cada fichero. Si se cambia de proveedor de IA, solo se toca `client.ts`.

---

## 5. Multi-tenancy

Cada restaurante/hotel es un **tenant**. Estrategia: **una DB con tenant_id en cada tabla**.

- Todas las queries filtran por `tenant_id`
- El middleware de Next.js extrae el tenant del usuario autenticado
- El superadmin puede ver todos los tenants

---

## 6. Roles (pendiente de confirmar)

Roles posibles por tenant:

| Rol | Acceso |
|---|---|
| `superadmin` | Panel admin. Solo nosotros. |
| `owner` | Todo el dashboard del tenant |
| `manager` | Todo menos facturacion/config |
| `waiter` | Comandas, encuestas |
| `bar` | Comandas de barra |
| `kitchen` | Solo modulo cocina |
| `readonly` | Solo ve metricas |

Pendiente: confirmar que roles exactos y si dependen del plan contratado.

---

## 7. Decisiones Pendientes (afectan al stack)

| Decision | Opciones | Impacto |
|---|---|---|
| ORM | Prisma vs Drizzle | Prisma mas maduro, Drizzle mas ligero |
| Tablet | PWA vs React Native | Depende del metodo de pago (QR = PWA, NFC/Bluetooth = nativa) |
| Pasarela pagos | Stripe vs Redsys vs ambas | Stripe mas facil de integrar, Redsys mas comun en Espana |
| WhatsApp BSP | Twilio vs 360dialog | Twilio mas completo, 360dialog mas barato |
| Cola de tareas | Inngest vs BullMQ | Inngest serverless-friendly, BullMQ necesita Redis |
| Proveedor IA | Solo Anthropic, solo OpenAI, o ambos | Afecta a costes y capacidades por modulo |

---

*Documento tecnico de referencia. Se actualizara conforme se resuelvan las decisiones pendientes.*
