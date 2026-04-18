# Business Plan & Analisis de Viabilidad

## Software SaaS 360 para Hosteleria y Hoteleria

**Fecha:** Febrero 2026
**Estado:** Fase de Conceptualizacion

---

## 1. Vision del Producto

Plataforma SaaS integral para restaurantes, hoteles, bares, cafeterias y franquicias que unifica en un solo sistema: **gestion operativa + marketing automatizado + reputacion online + analisis de datos + IA**.

**Propuesta de valor:** No es un TPV mas. Es un copiloto empresarial que ayuda al hostelero a tomar mejores decisiones, automatizar tareas repetitivas y aumentar su facturacion.

---

## 2. Planes y Pricing

### PLAN BASICO - 50 EUR/mes

**Target:** Pequenos negocios que quieren control y mejora continua.

| Funcionalidad | Detalle |
|---|---|
| Dashboard empresarial con IA | Metricas clave, tendencias, alertas |
| Analisis de resenas | Google, TripAdvisor, Booking - unificado |
| Desglose por IA de cada resena | Dia, hora, tipo de cliente, sentimiento, areas de mejora |
| Respuestas automaticas a resenas | Generadas por IA, personalizables |
| Automatizacion de reservas | Gestion inteligente con IA |

### PLAN PRO - 100 EUR/mes

**Target:** Negocios que quieren crecer y profesionalizar su imagen.

Incluye todo el Plan Basico mas:

| Funcionalidad | Detalle |
|---|---|
| Optimizacion automatica de contenido | Fotos, textos y ofertas mejorados por IA |
| Generacion de videos | Para Google Business, Facebook, Instagram, TikTok, YouTube |
| Marketing automatico con IA | Planificacion y publicacion de contenido |

### PLAN PREMIUM - 300 EUR/mes (anual: 3.400 EUR, ahorro de 200 EUR)

**Target:** Negocios profesionales que quieren la solucion 360 completa.

Incluye todo el Plan Pro mas:

| Funcionalidad | Detalle |
|---|---|
| Ofertas automaticas por email y WhatsApp | Segmentadas por perfil, temporada y rentabilidad |
| Chatbots inteligentes | Atencion al cliente 24/7 |
| IA para creacion de ofertas | Basadas en rentabilidad, temporada y perfil |
| Tablet de comandas y cobro | Toma de pedidos, pago y envio de datos al sistema |
| Analisis avanzado | Platos mas vendidos, perfiles de cliente, facturacion diaria/mensual/anual, margen por plato |
| Modulo de cocina | Gramos por plato, control de consumo semanal, planificacion de compras |
| Encuestas en tablet | Opinion, sugerencias, captacion de email/telefono |
| Integracion total | Resenas externas + datos internos en un unico panel |

---

## 3. Dudas y Decisiones Pendientes para Desarrollo

### 3.1 Arquitectura tecnica

- **Monolito vs Microservicios:** Con tantos modulos (resenas, marketing, cocina, pagos, chatbots), hay que decidir si empezar con un monolito modular e ir separando, o arrancar con microservicios desde el principio.
- **Multi-tenancy:** Cada restaurante/hotel es un tenant. Hay que definir si base de datos compartida con schema separation, o una DB por tenant.
- **Stack tecnologico:** No se ha definido. React/Next.js frontend? Node/Python backend? PostgreSQL? Que proveedor de IA (OpenAI, Anthropic, otro)?
- **Hosting:** Cloud (AWS, GCP, Azure)? El hosting debe estar en la UE por temas de RGPD.
- **App nativa vs webapp para la tablet:** Si la tablet va a procesar pagos, probablemente necesite ser una app nativa o al menos una PWA muy robusta.

### 3.2 Integraciones externas

- **APIs de resenas:** Google Business Profile API tiene acceso oficial. TripAdvisor tiene API pero es restrictiva. Booking.com tiene la Connectivity API pero es para partners. **No se puede hacer scraping sin riesgo legal.** Hay que investigar bien el acceso a cada API y sus costes.
- **Pasarela de pagos:** Stripe, Redsys (muy comun en Espana), Adyen? Cada una tiene costes y requisitos PCI DSS diferentes.
- **WhatsApp Business API:** Requiere un BSP (Business Solution Provider) como Twilio, MessageBird/Bird, 360dialog. Tiene coste por mensaje. A partir de julio 2025 cambia el modelo de precios.
- **Redes sociales:** APIs de Meta (Facebook, Instagram), TikTok, YouTube para publicacion automatica. Cada una tiene sus limitaciones y procesos de aprobacion.
- **Proveedores de IA:** Para analisis de texto, generacion de contenido, generacion de video. Los costes de IA a escala pueden ser significativos.

### 3.3 Modelo de negocio

- **Plan Premium 250 o 300 EUR?** Hay que decidirlo. Se podria testear con early adopters.
- **Costes operativos por cliente:** Cada cliente consume API de IA, WhatsApp, video, almacenamiento... Hay que calcular el margen real por plan.
- **Hardware de tablet:** Se incluye la tablet o el cliente pone la suya? Se cobra aparte?
- **Onboarding:** Un software tan completo necesita un proceso de alta asistida. Tiene coste. Se cobra setup fee?
- **Soporte:** Que nivel de soporte se ofrece por plan? Email, chat, telefono, soporte prioritario?
- **Contratos:** Mensual sin permanencia? Anual con descuento? Periodo de prueba gratuito?

---

## 4. Marco Legal en Espana - Puntos Criticos

> **AVISO: Esto es un resumen orientativo. Es imprescindible contar con asesoria legal especializada antes de lanzar el producto.**

### 4.1 RGPD / LOPDGDD - Proteccion de Datos

**Esto es LO MAS CRITICO del proyecto.** La plataforma maneja datos personales en casi todas sus funcionalidades.

**Obligaciones principales:**
- **Consentimiento expreso e inequivoco** para recoger datos de clientes (email, telefono, encuestas via tablet). No vale consentimiento tacito.
- **Informar claramente** de: finalidad, destinatarios, derechos (acceso, rectificacion, cancelacion, oposicion, olvido, limitacion, portabilidad).
- **Registro de Actividades de Tratamiento (RAT):** Obligatorio. Inventario de todos los tratamientos de datos.
- **Evaluacion de Impacto (EIPD/DPIA):** Probablemente obligatoria, ya que hay perfilado de clientes, decisiones automatizadas con IA y tratamiento a gran escala.
- **Delegado de Proteccion de Datos (DPO):** Recomendable para la empresa que desarrolla el SaaS, dado el volumen de datos que se va a manejar.
- **Privacy by Design:** La proteccion de datos debe estar integrada desde el diseno del software, no anadida despues.
- **Medidas de seguridad:** Tablets con contrasenas seguras, bloqueo automatico, cifrado de datos.
- **Contrato de encargado de tratamiento:** Entre el SaaS (encargado) y cada restaurante/hotel (responsable).

**Sanciones:** Hasta 20 millones EUR o 4% de facturacion global por infracciones muy graves.

### 4.2 Ley Antifraude / VeriFactu - Facturacion

**Si el software gestiona cobros y genera facturas, DEBE cumplir VeriFactu.**

**Requisitos:**
- Facturas **integritas, inalterables, trazables y auditables**.
- Hash SHA-256 encadenado cronologicamente.
- Firma electronica XAdES.
- Codigo QR obligatorio en cada factura.
- **Declaracion responsable** del fabricante ante la AEAT.

**Plazos:**
- **1 enero 2027:** Obligatorio para empresas (Impuesto de Sociedades).
- **1 julio 2027:** Obligatorio para autonomos.

**Implicacion:** Si se lanza antes de esas fechas, ya debe cumplir o tener un roadmap claro para cumplir a tiempo.

### 4.3 LSSI-CE - Comunicaciones Comerciales (Email/WhatsApp)

**Para enviar ofertas por email o WhatsApp se necesita:**
- **Consentimiento previo expreso** del destinatario.
- **Excepcion unica:** Si ya es cliente y las ofertas son de productos/servicios similares, Y se ofrece forma facil de darse de baja.
- Cada comunicacion debe ser **claramente identificable como comercial**.
- Debe incluir forma sencilla y gratuita de **darse de baja**.

**Sanciones:** Hasta 30.000 EUR por infracciones leves.

### 4.4 PSD2 / PCI DSS - Pagos con Tablet

**Si la tablet procesa pagos con tarjeta:**
- Cumplimiento **PCI DSS** obligatorio (almacenamiento/transmision de datos de tarjeta).
- Autenticacion reforzada **SCA** (dos factores: PIN + huella, etc.).
- Cumplimiento estandares EMV para pagos contactless.

**Recomendacion:** No procesar pagos directamente. Integrar con un proveedor certificado (Stripe Terminal, Redsys, SumUp, etc.) que asuma la carga PCI.

### 4.5 AI Act (UE) - Inteligencia Artificial

**Aplicacion plena: agosto 2026.** Pero ya hay obligaciones vigentes desde febrero 2025.

**Afecta directamente a:**
- **Chatbots:** Obligatorio informar al usuario de que habla con una IA, no con una persona.
- **Contenido generado por IA:** Obligatorio marcar que es contenido generado por IA (resenas contestadas, posts de redes, videos).
- **Perfilado de clientes:** Si la IA toma decisiones que afectan significativamente al cliente, puede clasificarse como sistema de alto riesgo.

### 4.6 Resenas de Terceros - Scraping

**El scraping de Google, TripAdvisor y Booking NO es automaticamente legal.**
- Puede violar los Terminos de Servicio de cada plataforma.
- Eludir medidas tecnicas anti-scraping puede ser delito penal.
- Los datos de resenas contienen datos personales (nombres, fotos).

**Recomendacion:** Usar APIs oficiales siempre que sea posible:
- Google Business Profile API (acceso relativamente facil).
- TripAdvisor Content API (acceso restrictivo, hay que aplicar).
- Booking.com Connectivity API (solo para partners oficiales).

### 4.7 Normativa de Hosteleria - Seguridad Alimentaria

**Si el modulo de cocina gestiona alimentos:**
- La **Ley 1/2025 de Desperdicio Alimentario** obliga a registrar trazabilidad de productos, fechas de caducidad, y plan de prevencion de desperdicio.
- Esto es una **oportunidad**: el modulo de cocina podria ayudar a cumplir esta ley automaticamente, lo que anade valor al producto.

---

## 5. Riesgos y Puntos de Atencion

### Riesgo Alto

| Riesgo | Descripcion | Mitigacion |
|---|---|---|
| Incumplimiento RGPD | Multas de hasta 20M EUR. Afecta a casi todo el producto. | Asesoria legal desde el dia 1. Privacy by Design. |
| Incumplimiento VeriFactu | Si se cobra/factura sin cumplir, sancion de la AEAT. | Implementar desde el principio o no incluir facturacion hasta estar listo. |
| Dependencia de APIs de terceros | Google, TripAdvisor, Booking pueden cortar acceso o cambiar precios. | Diversificar. No depender de una sola fuente. Tener plan B. |

### Riesgo Medio

| Riesgo | Descripcion | Mitigacion |
|---|---|---|
| Costes de IA descontrolados | Cada cliente consume tokens de IA, video, mensajes WhatsApp. | Calcular coste por cliente antes de fijar precios. Poner limites de uso. |
| Scope creep | El producto intenta hacer demasiadas cosas a la vez. | Lanzar con MVP (Plan Basico) e ir ampliando. |
| Competencia | Hay muchos TPV y software de hosteleria en Espana. | Diferenciarse con la IA y la integracion 360. |

### Riesgo Bajo pero Importante

| Riesgo | Descripcion | Mitigacion |
|---|---|---|
| Complejidad de onboarding | Software completo = curva de aprendizaje alta. | Onboarding asistido, tutoriales, soporte dedicado. |
| Soporte tecnico | Restaurantes no son usuarios tecnicos. | Soporte claro, rapido, en espanol. |

---

## 6. Costes Operativos y Margen por Plan

> **Nota:** Precios estimados a abril 2026. Los costes de APIs (especialmente OpenAI) pueden variar. Verificar precios actuales de cada proveedor antes de lanzar.

### 6.1 Costes fijos mensuales (independientes del numero de clientes)

| Concepto | Coste/mes | Notas |
|---|---|---|
| Servidor (Hetzner, UE) | 20-40 EUR | VPS con suficiente capacidad para los primeros 100-150 clientes. A partir de ahi, migrar a AWS |
| Redis (self-hosted) | 0 EUR | Se instala en el mismo servidor |
| Dominio + SSL | ~2 EUR | Dominio anual prorrateado |
| Cloudflare R2 (10GB) | <1 EUR | Crece con el numero de clientes |
| SendGrid (email) | 0-20 EUR | Gratis hasta 3.000 emails/mes, Pro ~20 EUR para 50.000/mes |
| Google Business Profile API | 0 EUR | Gratuita |
| **Total fijo** | **~25-65 EUR/mes** | |

### 6.2 Costes variables por cliente/mes (estimacion)

| Concepto | Plan Basico | Plan Pro | Plan Premium |
|---|---|---|---|
| OpenAI (analisis resenas + respuestas) | 3-8 EUR | 5-12 EUR | 8-20 EUR |
| OpenAI (marketing, posts, chatbot) | - | 3-8 EUR | 5-15 EUR |
| OpenAI (ofertas, chatbot avanzado) | - | - | 5-10 EUR |
| Freepik API (optimizacion fotos) | - | 3-5 EUR | 3-5 EUR |
| Twilio WhatsApp (soporte) | - | 5-15 EUR | 10-25 EUR |
| Twilio WhatsApp (marketing masivo) | - | - | 15-30 EUR |
| SendGrid (emails marketing) | - | - | 2-5 EUR |
| Stripe fees (1.5% + 0.25 EUR/tx) | - | - | Variable segun volumen |
| Cloudflare R2 (storage por cliente) | <0.50 EUR | 1-2 EUR | 2-5 EUR |
| **Total variable/cliente** | **~4-9 EUR** | **~17-42 EUR** | **~50-115 EUR** |

### 6.3 Margen por cliente/mes

| | Plan Basico (50 EUR) | Plan Pro (100 EUR) | Plan Premium (300 EUR) |
|---|---|---|---|
| Ingreso | 50 EUR | 100 EUR | 300 EUR |
| Coste variable (media) | ~6 EUR | ~30 EUR | ~80 EUR |
| **Margen bruto** | **~44 EUR (88%)** | **~70 EUR (70%)** | **~220 EUR (73%)** |

### 6.4 Punto de equilibrio (costes fijos + desarrollo)

Considerando solo Fase 1 (MVP, Plan Basico):

| Concepto | |
|---|---|
| Coste desarrollo Fase 1 | 6.300 EUR (pago unico) |
| Costes fijos mensuales | ~40 EUR/mes |
| Margen por cliente Basico | ~44 EUR/mes |
| **Clientes para cubrir costes fijos** | **1 cliente** |
| **Meses para amortizar desarrollo (con 10 clientes)** | **~15 meses** |
| **Meses para amortizar desarrollo (con 20 clientes)** | **~8 meses** |

> **Conclusion:** El Plan Basico tiene un margen excelente (~88%). Con 10-20 clientes se amortiza el desarrollo en menos de un ano. Los planes Pro y Premium tienen margenes menores por el consumo de APIs, pero el ingreso absoluto es mucho mayor.

### 6.5 Costes de hardware (Plan Premium, pago unico por cliente)

| Concepto | Coste estimado |
|---|---|
| Tablet Android (gama media) | 150-250 EUR |
| Impresora termica Bluetooth | 80-150 EUR |
| Stripe Reader S710 (futuro) | ~300 EUR |
| **Total hardware por cliente** | **~230-400 EUR** (sin Reader) |

Este coste se puede repercutir al cliente en el setup fee o incluirlo en el precio del plan anual.

---

## 7. Estrategia de Lanzamiento

### Fase 1 - MVP (~5 semanas)

Lanzar SOLO el **Plan Basico** con:
- Configuracion servidor (Hetzner UE), dominio, SSL, CI/CD
- Landing page, pagina de precios, registro y login
- Dashboard empresarial: datos de empresa, proveedores, agenda, calendario, contabilidad basica
- Integracion de resenas de Google (via API oficial)
- Analisis de resenas con IA (desglose por dia, hora, sentimiento, areas de mejora)
- Respuestas automaticas a resenas con IA
- Gestion basica de reservas
- Panel admin interno (gestion de tenants, suscripciones)
- Chat web para soporte basico

**Objetivo:** Validar con 5-10 restaurantes reales. Aprender. Iterar.

### Fase 2 - Expansion (~2.5 semanas, tras validar MVP)

Anadir funcionalidades del **Plan Pro**:
- Generacion de contenido para redes
- Optimizacion de fotos y textos

### Fase 3 - Producto Completo (~7 semanas, tras validar Plan Pro)

Funcionalidades del **Plan Premium**:
- Tablet + pagos
- WhatsApp + email marketing
- Chatbots
- Modulo de cocina

### Motivo de esta estrategia

Intentar construir todo a la vez es la forma mas comun de fracasar en SaaS. Mejor lanzar algo funcional, cobrar, aprender del cliente real, y escalar con ingresos.

---

## 8. Competencia en Espana (Referencia Rapida)

| Competidor | Enfoque principal | Pricing aproximado |
|---|---|---|
| Revo XEF | TPV + gestion de restaurante | Desde 59 EUR/mes |
| Last.app | TPV + delivery + reservas | Desde 49 EUR/mes |
| Covermanager | Gestion de reservas | Desde 79 EUR/mes |
| TheFork Manager | Reservas + visibilidad | Comision por reserva |
| Hosteltactil | TPV hosteleria | Desde 39 EUR/mes |
| Delectatech | Reputacion online + resenas | Desde 99 EUR/mes |

**Diferenciacion clave del proyecto:** Ninguno integra gestion + marketing con IA + resenas + cocina + pagos en un unico producto.

---

## 9. Decisiones Confirmadas

### Tablet y pagos

- [x] **Metodo de cobro:** Stripe Terminal con Tap to Pay inicialmente. Mas adelante, cuando el negocio funcione, integrar Stripe Reader S710. Solo disponible en Plan Premium.
- [x] **Plataforma tablet:** Android e iPad. Solo Plan Premium.
- [x] **Hardware incluido:** Si, se incluye tablet en el pack. Solo Plan Premium.
- [x] **Impresora termica:** Si, incluida en el pack.
- [x] **Cajon de dinero:** No.

### Modelo de negocio

- [x] **Plan Premium:** 300 EUR/mes. Anual: 3.400 EUR (ahorro de 200 EUR).
- [x] **Contratos:** Permanencia anual. Primer mes de prueba gratuito.
- [x] **Periodo de prueba:** 1 mes gratuito.
- [x] **Setup / Onboarding:** Mixto. Se proporciona plantilla Excel + videos explicativos + manual para que el empresario introduzca sus datos el mismo. Si quiere que lo haga el equipo del SaaS, se cobra un plus aparte.
- [x] **Soporte por plan:**
  - Plan Basico: Chat web integrado en el software (sin horario garantizado).
  - Plan Pro: WhatsApp Business standard con horario de atencion y comunicacion fluida.
  - Plan Premium: WhatsApp Business VIP prioritario, incluidos fines de semana.

### Integraciones

- [x] **Pasarela de pagos:** Stripe integrado + Redsys (190 EUR + IVA aparte para conectar con el banco). Redsys solo en Plan Premium.
- [ ] **Proveedor de WhatsApp Business API:** Pendiente de decidir (Twilio, 360dialog, otro).
- [x] **Plataformas de resenas:** Empezar solo con API oficial de Google. Cuando haya volumen de ventas, anadir TripAdvisor y Booking mediante partnership oficial (no scraping). Solo se analizan las resenas del local que tiene contratado el plan, no las de la competencia.

### Negocio y legal

- [x] **Tipo de empresa:** SL (a constituir).
- [x] **Experiencia en hosteleria:** Si.
- [x] **Contactos para beta testing:** Si.
- [x] **Registro de propiedad intelectual:** Si.

### Multi-tenancy

- [x] **Varios locales:** Si, un cliente puede tener varios locales (cadenas, franquicias) con una extension a precio adicional.

### Roles y permisos

- [x] **Roles confirmados:**
  - Jefe / Dueno: Control total del software.
  - Gerente: Control total del software.
  - Cocinero: Acceso exclusivo al area de cocina. No puede ver nada mas. Solo Plan Premium.
  - Sala / Barra: Acceso exclusivo a su area (comandas). No puede ver nada mas. Solo Plan Premium.
- [x] En Plan Basico y Pro, solo el jefe/dueno y gerente tienen acceso.

### Modulo de cocina e inventario

- [x] **Quien mete los datos:** El cocinero.
- [x] **Nivel de detalle:** Trazabilidad completa: gramos por plato, fechas de compra, caducidad, mermas, comandas a realizar, productos a pedir segun lo que falte, proveedores. Lo mismo aplica al area de barra/sala.
- [x] **Trazabilidad legal:** Si, se cumplira.
- [x] **Alergenos:** Si.
- [x] **Mermas y desperdicio:** Si.
- [x] **Alertas automaticas:** Si.

### Camaras de vigilancia y perfilado de clientes

- [x] **No.** No se integraran camaras ni perfilado biometrico.

---

## 10. Decisiones Pendientes

- [x] **Proveedor de WhatsApp Business API:** Twilio. Ya se usa en otros proyectos, funciona bien y no es caro.
- [ ] **Coste de IA en Plan Basico:** Ivan tiene dudas sobre si la auto-contestacion de resenas y la automatizacion de reservas con IA caben en el Plan Basico (50 EUR/mes) por coste de tokens de IA. Dependiendo del coste real, estas funcionalidades podrian moverse al Plan Pro.
- [x] **ORM:** Drizzle (type-safe nativo, ligero, mejor para multi-tenant).
- [x] **Tablet app:** React Native (obligado por Stripe Tap to Pay, que requiere SDK nativo).
- [x] **Cola de tareas:** BullMQ + Redis (servidor propio, sin dependencia externa).
- [x] **Proveedor de IA:** OpenAI (GPT) para texto (resenas, chatbot, ofertas, marketing). Freepik API para optimizacion de imagenes (Plan Pro). Video pendiente para Fase 2 (Runway, Synthesia u otro).

---

*Documento generado como guia inicial. No sustituye asesoria legal ni empresarial profesional.*
