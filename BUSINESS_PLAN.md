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

### PLAN PREMIUM - 250/300 EUR/mes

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

## 6. Recomendacion de Estrategia de Lanzamiento

### Fase 1 - MVP (meses 1-6)

Lanzar SOLO el **Plan Basico** con:
- Dashboard con metricas basicas
- Integracion de resenas de Google (via API oficial)
- Analisis basico con IA
- Respuestas automaticas a resenas

**Objetivo:** Validar con 5-10 restaurantes reales. Aprender. Iterar.

### Fase 2 - Expansion (meses 6-12)

Anadir funcionalidades del **Plan Pro**:
- Generacion de contenido para redes
- Optimizacion de fotos y textos

### Fase 3 - Producto Completo (meses 12-18+)

Funcionalidades del **Plan Premium**:
- Tablet + pagos
- WhatsApp + email marketing
- Chatbots
- Modulo de cocina

### Motivo de esta estrategia

Intentar construir todo a la vez es la forma mas comun de fracasar en SaaS. Mejor lanzar algo funcional, cobrar, aprender del cliente real, y escalar con ingresos.

---

## 7. Competencia en Espana (Referencia Rapida)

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

## 8. Preguntas que Resolver Antes de Empezar el Desarrollo

Estas preguntas determinan decisiones de arquitectura. Hay que responderlas antes de escribir codigo.

### Tablet y pagos

- [ ] Como se cobra en la tablet? (QR con link de pago, datafono externo Bluetooth tipo SumUp, lector integrado tipo Stripe Terminal, solo efectivo?)
- [ ] La tablet sera Android, iPad o ambos?
- [ ] Se incluye la tablet como hardware o el cliente pone la suya?
- [ ] Necesita imprimir tickets? (impresora termica via Bluetooth/WiFi)
- [ ] Necesita cajon de dinero?

### Modelo de negocio

- [ ] Plan Premium: 250 o 300 EUR/mes?
- [ ] Contratos mensuales sin permanencia o anuales con descuento?
- [ ] Periodo de prueba gratuito? Cuanto tiempo?
- [ ] Se cobra setup fee por el onboarding?
- [ ] Que nivel de soporte por plan? (email, chat, telefono, prioritario?)

### Integraciones

- [ ] Pasarela de pagos preferida? (Stripe, Redsys, ambas?)
- [ ] Proveedor de WhatsApp Business API? (Twilio, 360dialog, otro?)
- [ ] Que plataformas de resenas son prioritarias? (Google es la mas accesible via API. TripAdvisor y Booking son mas restrictivas.)

### Negocio y legal

- [ ] Empresa constituida (SL) o autonomo? Afecta a plazos de VeriFactu y responsabilidad legal.
- [ ] Tiene experiencia directa en el sector hostelero?
- [ ] Tiene contacto con restaurantes/hoteles para beta testing?
- [ ] Va a registrar la propiedad intelectual del software?

### Multi-tenancy

- [ ] Cada restaurante/hotel tiene un solo local o puede tener varios? (franquicias, cadenas)

### Roles y permisos

- [ ] Que roles necesita el cliente? (dueno, gerente, camarero, barra, cocina, solo lectura, otros?)
- [ ] Los roles disponibles dependen del plan contratado? (ej: Plan Basico solo dueno, Premium todos los roles)
- [ ] El personal de cocina tiene acceso solo a su modulo o ve mas cosas?
- [ ] El camarero/barra solo ve comandas o tambien metricas?

### Modulo de cocina e inventario

- [ ] Quien se encarga de meter los datos de inventario? (cocina, gerente, dueno?)
- [ ] Solo se registran gramos por plato o tambien trazabilidad completa? (lotes, proveedor, fecha de entrada, caducidad)
- [ ] Se necesita cumplir con la trazabilidad alimentaria legal? (Real Decreto 3484/2000, Ley 1/2025 de Desperdicio Alimentario)
- [ ] Se controlan alergenos por plato?
- [ ] Se registran mermas y desperdicio?
- [ ] Se generan alertas automaticas? (stock bajo, caducidad proxima, consumo anormal)

### Camaras de vigilancia y perfilado de clientes

- [ ] Quiere integrar camaras de vigilancia para analizar/perfilar clientes? Especificar exactamente que datos se quieren obtener (conteo de personas, genero, edad estimada, tiempo de estancia, zonas calientes, otro?)
- [ ] OJO LEGAL: El perfilado biometrico/facial esta clasificado como **alto riesgo o prohibido** segun el AI Act de la UE, y el RGPD lo considera **categoria especial de datos**. Requiere asesoria legal obligatoria antes de plantearlo.

---

*Documento generado como guia inicial. No sustituye asesoria legal ni empresarial profesional.*
