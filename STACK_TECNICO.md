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
| ORM | Drizzle | Type-safe nativo TypeScript, ligero, queries SQL directas, mejor para multi-tenant |
| Auth | Auth.js (NextAuth) | Multi-tenant, roles (superadmin, dueno, cocina, etc.) |
| IA (texto) | OpenAI (GPT) | Analisis de resenas, chatbot, generacion de contenido, ofertas |
| IA (imagenes) | Freepik API | Upscaling, retoque, background removal para fotos del negocio (Plan Pro). Empresa espanola, facilita RGPD |
| IA (video) | Pendiente (Fase 2) | Evaluar Runway, Synthesia u otro cuando se desarrolle el Plan Pro |
| Pagos | Stripe (principal) + Redsys (solo Premium, 190 EUR+IVA) | PCI DSS lo gestiona el proveedor. Stripe Terminal con Tap to Pay inicialmente, Stripe Reader S710 mas adelante |
| Email | SendGrid | Ofertas automaticas, transaccionales. Ya conocido por el equipo |
| WhatsApp | Twilio | BSP para WhatsApp Business API. Ya usado en otros proyectos |
| Storage | Cloudflare R2 | Fotos, videos, assets. Compatible con S3, sin costes de egress |
| Monorepo | Turborepo | Gestiona apps/web + apps/tablet + packages compartidos |
| Hosting | Hetzner (UE) | RGPD compliance, control total. Migrar a AWS cuando se superen ~100-150 clientes |
| Cola de tareas | BullMQ + Redis | Trabajos pesados de IA en background. Sin dependencia externa, control total en servidor propio |
| Tablet | React Native | Tap to Pay requiere SDK nativo. Tablet incluida en pack Premium. Android e iPad. Impresora termica incluida, sin cajon de dinero |

---

## 3. Estructura del Proyecto (Monorepo con Turborepo)

```
/apps
  /web                             → Next.js (dashboard + landing + admin + API)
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
        /marketing/                       Modulo de marketing (Plan Pro)
          /page.tsx
          /components/
          /actions.ts
        /cocina/                          Modulo de cocina (Plan Premium)
          /page.tsx
          /components/
          /actions.ts
        /pagos/                           Modulo de pagos/facturacion (Plan Premium)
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
        /encuestas/                       Modulo de encuestas (Plan Premium)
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

      /api                             → API routes (sirven a web y tablet)
        /resenas/
        /reservas/
        /marketing/
        /cocina/
        /pagos/
        /comunicaciones/
        /analytics/
        /encuestas/
        /webhooks/                        Callbacks de Stripe, WhatsApp, Google, etc.

    /components                        → Componentes UI de la web
      /ui/                                Botones, inputs, modals, tablas, etc.
      /layout/                            Sidebar, header, navigation
      /charts/                            Graficos para analytics

    /middleware.ts                     → Middleware de Next.js (auth, tenant, roles)

  /tablet                          → React Native (comandas + cobro + encuestas) - Solo Plan Premium, Fase 3
    /src
      /screens/
        /comandas/                        Toma de pedidos
        /cobro/                           Stripe Tap to Pay / Reader S710
        /encuestas/                       Encuestas al cliente antes de pagar
      /components/                      Componentes UI de la tablet
      /services/
        /api.ts                           Cliente HTTP para consumir API de /apps/web
        /stripe-terminal.ts               SDK Stripe Terminal (Tap to Pay)
        /printer.ts                       Conexion con impresora termica

/packages
  /shared                          → Codigo compartido entre web y tablet
    /types/                            Tipos TypeScript compartidos
    /validators/                       Validaciones (zod schemas) compartidas
    /constants/                        Constantes (roles, planes, limites, etc.)

  /db                              → Base de datos (compartida)
    /schema.ts                         Schema de Drizzle
    /queries/                          Queries reutilizables por modulo
      /resenas.ts
      /reservas.ts
      /cocina.ts
      /pagos.ts
      /...

  /services                       → Logica de negocio (compartida)
    /resenas.ts
    /reservas.ts
    /cocina.ts
    /pagos.ts
    /suscripciones.ts
    /...

  /ai                             → Logica de IA por modulo
    /openai-client.ts                 Cliente OpenAI (configuracion comun) - texto
    /freepik-client.ts                Cliente Freepik API (configuracion comun) - imagenes (Plan Pro)
    /resenas.ts                       Prompts y funciones IA para resenas [OpenAI]
    /marketing.ts                     Prompts y funciones IA para marketing [OpenAI]
    /imagenes.ts                      Upscaling, retoque, background removal [Freepik]
    /chatbot.ts                       Prompts y funciones IA para chatbot [OpenAI]
    /ofertas.ts                       Prompts y funciones IA para ofertas [OpenAI]

  /integrations                    → APIs externas
    /google-business.ts               Google Business Profile API
    /stripe.ts                        Stripe / pasarela de pagos
    /whatsapp.ts                      WhatsApp Business API (Twilio)
    /social/                          Redes sociales (Plan Pro)
      /meta.ts                          Facebook + Instagram
      /tiktok.ts
      /youtube.ts

  /auth                           → Configuracion de auth, roles, permisos

turbo.json                         → Configuracion de Turborepo
```

**Para el MVP (Fase 1)** solo se desarrolla `/apps/web`. La tablet (`/apps/tablet`) es Fase 3 (meses 12-18+).

---

## 4. Logica de IA

Tres proveedores separados por especialidad:

```
/packages/ai/
  openai-client.ts   → Conexion con OpenAI (API key, config) - texto
  freepik-client.ts  → Conexion con Freepik API (API key, config) - imagenes (Plan Pro)
  resenas.ts         → analizarResena(), generarRespuesta() [OpenAI]
  marketing.ts       → generarPostInstagram(), optimizarTexto(), generarDescripcion() [OpenAI]
  imagenes.ts        → upscaleImagen(), quitarFondo(), mejorarFoto() [Freepik]
  chatbot.ts         → responderCliente() [OpenAI]
  ofertas.ts         → sugerirOferta(), calcularRentabilidad() [OpenAI]
```

Cada funcion de IA recibe datos y devuelve resultados estructurados. Los prompts estan dentro de cada fichero. Video se anadira en Fase 2 con proveedor por decidir (Runway, Synthesia u otro).

---

## 5. Multi-tenancy

Cada restaurante/hotel es un **tenant**. Estrategia: **una DB con tenant_id en cada tabla**.

- Todas las queries filtran por `tenant_id`
- El middleware de Next.js extrae el tenant del usuario autenticado
- El superadmin puede ver todos los tenants

---

## 6. Roles (confirmados)

| Rol | Acceso | Plan |
|---|---|---|
| `superadmin` | Panel admin. Solo el equipo del SaaS. | Interno |
| `owner` | Control total del dashboard del tenant | Todos |
| `manager` | Control total del dashboard del tenant | Todos |
| `kitchen` | Solo modulo cocina. No ve nada mas. | Solo Premium |
| `bar_room` | Solo area de sala/barra (comandas). No ve nada mas. | Solo Premium |

En Plan Basico y Pro solo tienen acceso owner y manager.

---

## 7. Nota

Todas las decisiones tecnicas han sido resueltas. No quedan pendientes de stack.

---

*Documento tecnico de referencia. Ultima actualizacion: abril 2026.*
