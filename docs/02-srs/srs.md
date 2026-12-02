# Especificación de Requerimientos de Software (SRS) — SaaS Gestión y Reservas para Barberías

**Estándar de Referencia:** IEEE Std 830-1998  
**Versión:** 1.0.0  
**Estado:** Aprobado para Diseño e Implementación  
**Fuente de Verdad Funcional:** [`historias-de-usuario.md`](../01-historias-usuario/historias-de-usuario.md) (`HU-01` a `HU-54`)

---

## 1. Introducción

### 1.1 Propósito

Este documento define de forma formal, verificable y trazable los requerimientos funcionales y no funcionales de la plataforma **SaaS B2B Multi-Tenant de Gestión y Reservas para Barberías en Latinoamérica**. Sirve como contrato técnico entre arquitectura, backend (Java 21 + Spring Boot 3.4+), frontend (Next.js 15+ App Router) y QA.

### 1.2 Alcance del Sistema (V1 MVP vs. V2 Escalado)

El sistema opera bajo una jerarquía multi-tenant **`Organization` → `Branch` → `Staff/Users`**, con planes comerciales por sede (**Básico**, **Pro**, **Multi-Sede**), periodo de prueba automático de **14 días** sin tarjeta y pasarelas locales (**Wompi**, **MercadoPago**, **Nequi**, **PSE**).

| Capacidad / Módulo | V1 (MVP Lanzamiento) | V2 (Escalado y Optimización) |
| :--- | :--- | :--- |
| **Multi-Tenancy y Seguridad** | Registro en < 2 min, `slug` único, aislamiento estricto por `organization_id`, RBAC (`SUPERADMIN`, `OWNER`, `BARBER`), enmascaramiento de teléfono para barberos, recuperación de contraseña, auditoría inmutable (`HU-01` a `HU-08`, con multi-sede básico en `HU-04`). | SSO / OAuth2 social para dueños, 2FA opcional para `OWNER`/`SUPERADMIN`, políticas granulares por recepcionista dedicado. |
| **Catálogo, Barberos y Horarios** | Servicios, combos, barberos, comisiones por defecto y personalizadas por tipo de servicio, horarios partidos, barberos flotantes entre sedes, bloqueos, domicilio con buffer de traslado, perfil público (`HU-09` a `HU-17`). | Reglas dinámicas de precios por franja horaria (happy hour / fin de semana) y cálculo automático de distancia por geocodificación. |
| **Página Pública de Reservas (`/[slug]`)** | Reserva sin login (nombre + WhatsApp), selección de sede, servicio(s) + barbero o "Cualquiera disponible", slots reales en UTC convertidos a TZ de sede, prevención atómica de doble reserva (`EXCLUDE USING gist`), solicitud de domicilio, comprobante `.ics`/calendario, cancelación/reprogramación por enlace único, bloqueo por No-Show (`HU-18` a `HU-26`). | Abono anticipado obligatorio en línea integrado con Wompi/MercadoPago para clientes marcados por No-Show y lista de espera inteligente. |
| **Operación Diaria en Local** | Agenda por columnas por barbero, vista móvil cronológica del barbero, Walk-in (< 10s), cambio de estado en 1 toque, reasignación individual y masiva por ausencia, pasaporte de estilo (notas + foto), historial de visitas, pantalla de sala de espera en TV/tablet (`HU-27` a `HU-35`). | Actualización en tiempo real por WebSockets/SSE para pantalla de sala de espera y notificaciones push en PWA. |
| **Caja, Vales, Inventario y Liquidación** | Cobro de cita con congelamiento de precio y comisión, pagos mixtos + propina 100% barbero, vales/adelantos, venta rápida de productos con descuento de stock, inventario básico con alertas, gastos operativos, liquidación por rango, vista de ganancias del barbero, cierre de caja diario (`HU-36` a `HU-44`). | Facturación electrónica local (DIAN / SUNAT / AFIP / SAT) y lector de código de barras USB/cámara. |
| **Notificaciones y Retención** | Correo inmediato de confirmación/cancelación (`HU-45`), botón de recordatorio WhatsApp 1-clic (`wa.me`, `HU-46`), lista de reactivación > 30 días (`HU-48`), infraestructura de jobs para recordatorio 2h antes en plan Pro (`HU-47`). | Envío automatizado vía WhatsApp Business Cloud API / Twilio para plan Pro sin intervención manual. |
| **Monetización SaaS y SuperAdmin** | Trial automático 14 días (`HU-49`), selección de planes (Mensual/Trimestral/Anual) y checkout Wompi/MercadoPago (`HU-50`), bloqueo gradual por mora con días de gracia (`HU-51`), dashboard global MRR (`HU-52`), activación/extensión/suspensión manual (`HU-53`), métricas de adopción 7 días (`HU-54`). | Facturación recurrente tokenizada automática, cupones de descuento y programa de referidos entre barberías. |

### 1.3 Perfiles de Usuario y Matriz de Acceso

| Perfil | Autenticación | Ámbito de Datos | Capacidades Principales |
| :--- | :--- | :--- | :--- |
| **`SUPERADMIN`** | JWT Stateless + Cookie HttpOnly (`/admin/*`) | Global (todas las `Organization`) | Dashboard MRR, métricas de adopción (7d), activación/suspensión manual, extensión de trial, gestión de planes. |
| **`OWNER`** | JWT Stateless + Cookie HttpOnly (`/app/*`) | Limitado a su `organization_id` (1 o N `Branch`) | Configuración total de marca, sedes, barberos, servicios, comisiones, caja, vales, inventario, gastos, liquidaciones, suscripción y auditoría. |
| **`BARBER`** | JWT Stateless + Cookie HttpOnly (`/app/*`) | Limitado a su `organization_id` y su `barber_id` (y sedes asignadas) | Agenda propia (día/semana), Walk-in, cambio de estado de cita, pasaporte de estilo, historial de cortes, venta rápida, consulta de ganancias y vales. **Teléfonos de clientes enmascarados.** |
| **`CLIENT`** | Sin login (`/[slug]`, `/r/[token]`) | Público de una `Branch` + sus propias citas por token único | Consulta de disponibilidad, reserva sin contraseña, solicitud de domicilio, descarga de comprobante/calendario, cancelación/reprogramación mediante `cancel_token`. |

---

## 2. Matriz de Trazabilidad Completa (`HU-01` a `HU-54`)

| HU | RF | Módulo | Bounded Context | Prioridad | Fase |
| :--- | :--- | :--- | :--- | :--- | :--- |
| HU-01 | RF-01 | M1: Onboarding & Seguridad | `identity` + `billing` | Crítica | V1 MVP |
| HU-02 | RF-02 | M1: Onboarding & Seguridad | `identity` | Crítica | V1 MVP |
| HU-03 | RF-03 | M1: Onboarding & Seguridad | Transversal | Crítica | V1 MVP |
| HU-04 | RF-04 | M1: Onboarding & Seguridad | `identity` | Alta | V1 MVP |
| HU-05 | RF-05 | M1: Onboarding & Seguridad | `identity` | Crítica | V1 MVP |
| HU-06 | RF-06 | M1: Onboarding & Seguridad | `identity` / `scheduling` | Crítica | V1 MVP |
| HU-07 | RF-07 | M1: Onboarding & Seguridad | `identity` | Alta | V1 MVP |
| HU-08 | RF-08 | M1: Onboarding & Seguridad | Transversal (Audit) | Crítica | V1 MVP |
| HU-09 | RF-09 | M2: Negocio, Barberos, Servicios | `scheduling` | Crítica | V1 MVP |
| HU-10 | RF-10 | M2: Negocio, Barberos, Servicios | `scheduling` | Media | V1 MVP |
| HU-11 | RF-11 | M2: Negocio, Barberos, Servicios | `identity` / `scheduling` | Crítica | V1 MVP |
| HU-12 | RF-12 | M2: Negocio, Barberos, Servicios | `finance` / `scheduling` | Alta | V1 MVP |
| HU-13 | RF-13 | M2: Negocio, Barberos, Servicios | `scheduling` | Crítica | V1 MVP |
| HU-14 | RF-14 | M2: Negocio, Barberos, Servicios | `scheduling` | Alta | V1 MVP |
| HU-15 | RF-15 | M2: Negocio, Barberos, Servicios | `scheduling` | Alta | V1 MVP |
| HU-16 | RF-16 | M2: Negocio, Barberos, Servicios | `scheduling` | Alta | V1 MVP |
| HU-17 | RF-17 | M2: Negocio, Barberos, Servicios | `identity` | Media | V1 MVP |
| HU-18 | RF-18 | M3: Página Pública | `scheduling` | Crítica | V1 MVP |
| HU-19 | RF-19 | M3: Página Pública | `scheduling` | Alta | V1 MVP |
| HU-20 | RF-20 | M3: Página Pública | `scheduling` | Crítica | V1 MVP |
| HU-21 | RF-21 | M3: Página Pública | `scheduling` | Crítica | V1 MVP |
| HU-22 | RF-22 | M3: Página Pública | `scheduling` | Crítica | V1 MVP |
| HU-23 | RF-23 | M3: Página Pública | `scheduling` | Alta | V1 MVP |
| HU-24 | RF-24 | M3: Página Pública | `scheduling` | Alta | V1 MVP |
| HU-25 | RF-25 | M3: Página Pública | `scheduling` | Alta | V1 MVP |
| HU-26 | RF-26 | M3: Página Pública | `scheduling` / `finance` | Media | V1/V2 |
| HU-27 | RF-27 | M4: Operación Diaria | `scheduling` | Crítica | V1 MVP |
| HU-28 | RF-28 | M4: Operación Diaria | `scheduling` | Crítica | V1 MVP |
| HU-29 | RF-29 | M4: Operación Diaria | `scheduling` | Crítica | V1 MVP |
| HU-30 | RF-30 | M4: Operación Diaria | `scheduling` | Crítica | V1 MVP |
| HU-31 | RF-31 | M4: Operación Diaria | `scheduling` | Alta | V1 MVP |
| HU-32 | RF-32 | M4: Operación Diaria | `scheduling` | Alta | V1 MVP |
| HU-33 | RF-33 | M4: Operación Diaria | `scheduling` | Alta | V1 MVP |
| HU-34 | RF-34 | M4: Operación Diaria | `scheduling` | Media | V1 MVP |
| HU-35 | RF-35 | M4: Operación Diaria | `scheduling` | Media | V1 MVP |
| HU-36 | RF-36 | M5: Caja, Vales, Inventario | `finance` | Crítica | V1 MVP |
| HU-37 | RF-37 | M5: Caja, Vales, Inventario | `finance` | Alta | V1 MVP |
| HU-38 | RF-38 | M5: Caja, Vales, Inventario | `finance` | Alta | V1 MVP |
| HU-39 | RF-39 | M5: Caja, Vales, Inventario | `finance` | Alta | V1 MVP |
| HU-40 | RF-40 | M5: Caja, Vales, Inventario | `finance` | Media | V1 MVP |
| HU-41 | RF-41 | M5: Caja, Vales, Inventario | `finance` | Media | V1 MVP |
| HU-42 | RF-42 | M5: Caja, Vales, Inventario | `finance` | Crítica | V1 MVP |
| HU-43 | RF-43 | M5: Caja, Vales, Inventario | `finance` | Alta | V1 MVP |
| HU-44 | RF-44 | M5: Caja, Vales, Inventario | `finance` | Alta | V1 MVP |
| HU-45 | RF-45 | M6: Notificaciones & Retención | `scheduling` | Alta | V1 MVP |
| HU-46 | RF-46 | M6: Notificaciones & Retención | `scheduling` | Alta | V1 MVP |
| HU-47 | RF-47 | M6: Notificaciones & Retención | `scheduling` / `billing` | Media | V1/V2 |
| HU-48 | RF-48 | M6: Notificaciones & Retención | `scheduling` | Media | V1 MVP |
| HU-49 | RF-49 | M7: Monetización & SuperAdmin | `billing` | Crítica | V1 MVP |
| HU-50 | RF-50 | M7: Monetización & SuperAdmin | `billing` | Crítica | V1 MVP |
| HU-51 | RF-51 | M7: Monetización & SuperAdmin | `billing` | Crítica | V1 MVP |
| HU-52 | RF-52 | M7: Monetización & SuperAdmin | `billing` | Alta | V1 MVP |
| HU-53 | RF-53 | M7: Monetización & SuperAdmin | `billing` | Alta | V1 MVP |
| HU-54 | RF-54 | M7: Monetización & SuperAdmin | `billing` | Media | V1 MVP |

---

## 3. Requerimientos Funcionales Detallados

### 3.1 Módulo 1: Onboarding, Multi-Tenancy y Seguridad (`RF-01` a `RF-08`)

- **RF-01 (HU-01) — Registro de Barbería:**
  - **Regla de Negocio:** Crea atómicamente `Organization`, `Branch` principal (con zona horaria IANA por defecto p. ej. `America/Bogota`, moneda local p. ej. `COP`), usuario `OWNER` (contraseña con BCrypt cost >= 10) y `Subscription` en estado `TRIAL` por 14 días calendario.
  - **Precondiciones:** Correo no registrado previamente en el sistema.
  - **Flujo Alterno / Errores:** Correo duplicado → `409 Conflict` (`EMAIL_ALREADY_EXISTS`); formato inválido → `422 Unprocessable Entity`.

- **RF-02 (HU-02) — Generación y Validación de Slug Único:**
  - **Regla de Negocio:** El sistema normaliza el nombre del negocio a minúsculas ASCII (`[a-z0-9-]`), elimina tildes y espacios duplicados, y verifica disponibilidad en tiempo real. Si ya existe, sugiere sufijos numéricos (`barberia-imperio-2`). Reservados: `api`, `app`, `admin`, `webhooks`, `login`, `register`.
  - **Precondiciones:** Nombre de negocio de 3 a 60 caracteres.
  - **Flujo Alterno / Errores:** Slug ocupado o palabra reservada → `409 Conflict` (`SLUG_UNAVAILABLE`) con lista de sugerencias.

- **RF-03 (HU-03) — Aislamiento Estricto Multi-Tenant:**
  - **Regla de Negocio:** Toda entidad de negocio pertenece a un `organization_id`. El `TenantContext` se extrae exclusivamente del JWT firmado (para `/api/app/*`) o de la resolución del `slug` público (para `/api/public/*`), nunca de headers modificables por el cliente sin verificación. Toda consulta SQL incluye predicado por `organization_id`.
  - **Precondiciones:** Petición autenticada o resuelta por slug válido.
  - **Flujo Alterno / Errores:** Intento de acceso cruzado por ID de otro tenant → `404 Not Found` o `403 Forbidden` (sin filtrar existencia del recurso ajeno).

- **RF-04 (HU-04) — Gestión de Múltiples Sedes:**
  - **Regla de Negocio:** Un `OWNER` puede crear y editar múltiples `Branch` dentro de su `Organization` y cambiar de sede activa desde el selector de contexto sin cerrar sesión. Sujeto a límite del plan activo (Básico: 1 sede; Pro: hasta 2 sedes; Multi-Sede: ilimitadas según suscripción).
  - **Precondiciones:** Usuario con rol `OWNER` y suscripción activa o en trial.
  - **Flujo Alterno / Errores:** Supera límite de sedes del plan → `402 Payment Required` (`PLAN_BRANCH_LIMIT_REACHED`).

- **RF-05 (HU-05) — Inicio de Sesión y Redirección por Roles:**
  - **Regla de Negocio:** Autenticación stateless mediante JWT firmado (HS256/RS256) almacenado por el BFF Next.js en cookies `HttpOnly`, `Secure`, `SameSite=Lax`. El payload incluye `user_id`, `organization_id` (nullable solo para `SUPERADMIN`), `role`, `barber_id` (si aplica). El frontend redirige: `SUPERADMIN` → `/admin`, `OWNER` → `/app/agenda`, `BARBER` → `/app/mi-agenda`.
  - **Precondiciones:** Usuario activo (`is_active = true`).
  - **Flujo Alterno / Errores:** Credenciales inválidas → `401 Unauthorized`; usuario desactivado → `403 Forbidden`.

- **RF-06 (HU-06) — Privacidad y Enmascaramiento de Teléfonos:**
  - **Regla de Negocio:** Cuando el rol autenticado es `BARBER`, todo DTO de respuesta que contenga teléfono de cliente (`phone`) debe aplicar enmascaramiento en capa de serialización/aplicación en backend (ej. `+57 300 *** 4567`, mostrando únicamente código país/prefijo y últimos 4 dígitos). El `OWNER` visualiza el número completo.
  - **Precondiciones:** Sesión activa con rol `BARBER`.
  - **Flujo Alterno / Errores:** El barbero nunca recibe el número completo en el payload JSON; el botón de recordatorio WhatsApp en el backend/frontend para barbero utiliza un redirect seguro o está restringido según política de la sede.

- **RF-07 (HU-07) — Recuperación de Contraseña:**
  - **Regla de Negocio:** Genera un token criptográfico aleatorio (mín. 256 bits) almacenado como hash SHA-256 con expiración de 30 minutos y un solo uso. Envía enlace al correo registrado sin revelar si el correo existe en la respuesta pública.
  - **Precondiciones:** Solicitud con correo válido; rate limit máx. 3 solicitudes cada 15 min por IP/correo.
  - **Flujo Alterno / Errores:** Token expirado o ya consumido → `400 Bad Request` (`TOKEN_INVALID_OR_EXPIRED`).

- **RF-08 (HU-08) — Auditoría Inmutable de Acciones Críticas:**
  - **Regla de Negocio:** Registro append-only en tabla `audit_logs` sin operaciones `UPDATE` ni `DELETE` expuestas. Registra obligatoriamente: cancelación/reasignación de citas, creación/edición de pagos, registro/anulación de vales, ajustes manuales de inventario, cambios de estado de suscripción. Almacena `organization_id`, `actor_user_id`, `entity_type`, `entity_id`, `action`, `previous_state` (JSONB), `new_state` (JSONB), `ip_address`, `created_at` (UTC).
  - **Precondiciones:** Ejecución de cualquier comando crítico de dominio.
  - **Flujo Alterno / Errores:** Si falla la escritura de auditoría dentro de la transacción de negocio, se revierte toda la transacción (`ROLLBACK`).

---

### 3.2 Módulo 2: Configuración del Negocio, Barberos y Servicios (`RF-09` a `RF-17`)

- **RF-09 (HU-09) — Gestión de Servicios:**
  - **Regla de Negocio:** CRUD lógico (`is_active` para desactivar sin romper historial). Campos: `name`, `description`, `price` (`NUMERIC(12,2) >= 0`), `duration_minutes` (múltiplo de 5 o 15 min, > 0), `home_service_allowed` (boolean), `home_service_surcharge`.
  - **Precondiciones:** Rol `OWNER`.
  - **Flujo Alterno / Errores:** Duración <= 0 o precio negativo → `422 Unprocessable Entity`.

- **RF-10 (HU-10) — Creación de Combos Promocionales:**
  - **Regla de Negocio:** Un combo agrupa 2 o más servicios activos con `combo_price` y `total_duration_minutes` configurables (por defecto suma de duraciones, editable por el dueño). Al reservarse, se registra como ítem de la cita congelando su precio y duración total.
  - **Precondiciones:** Al menos 2 servicios activos en la misma `Organization`.
  - **Flujo Alterno / Errores:** Combo con menos de 2 servicios → `422 Unprocessable Entity`.

- **RF-11 (HU-11) — Gestión de Barberos:**
  - **Regla de Negocio:** Crea el perfil `Barber` asociado a un `User` con rol `BARBER`, `display_name`, `avatar_url`, `default_commission_rate` (`0.00` a `100.00`), y asignación a una o más `Branch`.
  - **Precondiciones:** Rol `OWNER`.
  - **Flujo Alterno / Errores:** Porcentaje fuera de `[0, 100]` → `422 Unprocessable Entity`.

- **RF-12 (HU-12) — Comisiones Personalizadas por Tipo/Servicio:**
  - **Regla de Negocio:** Precedencia de cálculo de comisión: (1) Regla específica `(barber_id, service_id, modality)` → (2) Regla por modalidad (`IN_SHOP` vs `HOME_SERVICE` vs `PRODUCT`) → (3) `default_commission_rate` del barbero.
  - **Precondiciones:** Barbero y servicio/producto existentes en la `Organization`.
  - **Flujo Alterno / Errores:** Regla duplicada para misma tupla → `409 Conflict` (se actualiza la existente).

- **RF-13 (HU-13) — Horarios Laborales por Barbero (Turnos Partidos):**
  - **Regla de Negocio:** Soporta múltiples franjas por día de la semana (`day_of_week` 1..7) para un mismo barbero en una sede (ej. `08:00-12:00` y `14:00-20:00`). Valida que `start_time < end_time` y que dos franjas del mismo barbero el mismo día no se solapen.
  - **Precondiciones:** Rol `OWNER` o `BARBER` (si el dueño habilita autoedición).
  - **Flujo Alterno / Errores:** Franjas solapadas en el mismo día → `409 Conflict` (`SCHEDULE_OVERLAP`).

- **RF-14 (HU-14) — Barberos Flotantes entre Sedes:**
  - **Regla de Negocio:** Un barbero puede tener franjas asignadas a distintas `Branch` en la semana o incluso en el mismo día. La validación de horarios impide solapamiento entre franjas del mismo `barber_id` sin importar la `branch_id`, y la restricción anti-doble-reserva opera por `barber_id` globalmente.
  - **Precondiciones:** `Organization` con >= 2 sedes activas.
  - **Flujo Alterno / Errores:** Intento de asignar horario en Sede B que se cruza con Sede A → `409 Conflict` (`CROSS_BRANCH_SCHEDULE_CONFLICT`).

- **RF-15 (HU-15) — Bloqueos de Tiempo y Descansos:**
  - **Regla de Negocio:** Permite crear `time_blocks` (`barber_id`, `branch_id` opcional o todas, `start_at`, `end_at`, `reason`, `block_type`: `LUNCH`, `PERSONAL`, `VACATION`). Los bloqueos excluyen inmediatamente esos rangos de la disponibilidad pública.
  - **Precondiciones:** `start_at < end_at`.
  - **Flujo Alterno / Errores:** Si existen citas `CONFIRMED` dentro del rango a bloquear, el sistema advierte y devuelve la lista de citas afectadas (`409 Conflict` con detalle) salvo confirmación explícita de mantenerlas o reasignarlas.

- **RF-16 (HU-16) — Configuración de Servicio a Domicilio y Buffer:**
  - **Regla de Negocio:** Por barbero/sede se configura `home_service_enabled`, horario permitido de domicilio, `travel_buffer_before_min` y `travel_buffer_after_min` (ej. 20 min antes y 20 min después). Al agendar un domicilio de duración $D$, el intervalo bloqueado en agenda es $[T_{inicio} - B_{antes},\; T_{inicio} + D + B_{después}]$.
  - **Precondiciones:** Barbero habilitado para domicilios.
  - **Flujo Alterno / Errores:** Buffer negativo → `422 Unprocessable Entity`.

- **RF-17 (HU-17) — Personalización de Perfil Público:**
  - **Regla de Negocio:** Permite subir logo (validado por MIME type PNG/JPG/WEBP, máx. 2 MB), dirección textual, coordenadas o URL de Google Maps, enlaces de Instagram/TikTok/WhatsApp y colores/descripción de la sede para renderizar `/{slug}`.
  - **Precondiciones:** Rol `OWNER`.
  - **Flujo Alterno / Errores:** Archivo supera 2 MB o formato no permitido → `413 Payload Too Large` / `415 Unsupported Media Type`.

---

### 3.3 Módulo 3: Página Pública de Reservas (`RF-18` a `RF-26`)

- **RF-18 (HU-18) — Reserva Sin Contraseña:**
  - **Regla de Negocio:** El cliente agenda ingresando `full_name` y `phone` (normalizado a formato E.164 según país de la sede). El sistema busca o crea un `Client` dentro de la `Organization` (`UNIQUE (organization_id, phone)`). No requiere contraseña ni sesión.
  - **Precondiciones:** Suscripción de la barbería no suspendida (`status != SUSPENDED`).
  - **Flujo Alterno / Errores:** Teléfono inválido → `422 Unprocessable Entity`; barbería suspendida por mora → `403 Forbidden` / vista de "Agenda temporalmente no disponible".

- **RF-19 (HU-19) — Selección de Sede:**
  - **Regla de Negocio:** Si la `Organization` tiene > 1 sede activa, `/{slug}` muestra primero el selector de sedes con dirección y horarios; si tiene exactamente 1 sede, la preselecciona automáticamente.
  - **Precondiciones:** Al menos 1 sede activa.
  - **Flujo Alterno / Errores:** Slug inexistente → `404 Not Found`.

- **RF-20 (HU-20) — Selección de Servicio(s) y Barbero / "Cualquiera Disponible":**
  - **Regla de Negocio:** El cliente selecciona 1 o más servicios/combos (sumando duraciones $D_{total}$ y precios). Puede elegir un barbero específico o `"ANY"` ("Cualquiera disponible"). Si elige `"ANY"`, el backend muestra la unión de slots donde al menos un barbero elegible esté libre y asigna al confirmar el barbero con menor carga del día (balanceo equitativo) o primer disponible determinista.
  - **Precondiciones:** Servicios activos en la sede.
  - **Flujo Alterno / Errores:** Ningún barbero ofrece el servicio seleccionado → `422 Unprocessable Entity`.

- **RF-21 (HU-21) — Cálculo Real de Disponibilidad:**
  - **Regla de Negocio:** Calcula slots disponibles en pasos configurables (por defecto 15 o 30 min) intersectando: horarios laborales del barbero en esa sede + ausencia de citas activas (`PENDING`, `CONFIRMED`, `IN_PROGRESS`) + ausencia de `time_blocks` + margen mínimo de anticipación (ej. no mostrar horas pasadas). Todo se calcula en UTC y se presenta en la zona horaria IANA de la sede.
  - **Precondiciones:** Sede, servicio(s) y fecha válida.
  - **Flujo Alterno / Errores:** Día sin disponibilidad → retorna lista vacía con sugerencia del próximo día disponible.

- **RF-22 (HU-22) — Prevención Atómica de Doble Reserva:**
  - **Regla de Negocio:** La tabla `appointments` posee una restricción PostgreSQL `EXCLUDE USING gist (barber_id WITH =, occupied_range WITH &&) WHERE (status IN ('PENDING', 'CONFIRMED', 'IN_PROGRESS'))`, donde `occupied_range` (`tstzrange`) incluye los buffers de domicilio si aplica. Si dos clientes confirman el mismo segundo, el segundo recibe `409 Conflict` (`SLOT_ALREADY_BOOKED`) junto con hasta 3 horarios cercanos disponibles calculados en la respuesta.
  - **Precondiciones:** Slot aparentemente libre al momento del envío.
  - **Flujo Alterno / Errores:** Colisión de concurrencia (`SQLState 23P01`) → `409 Conflict` con payload `nearby_slots[]`.

- **RF-23 (HU-23) — Solicitud de Servicio a Domicilio:**
  - **Regla de Negocio:** Si la sede/barbero habilita domicilio, el cliente puede activar modalidad `HOME_SERVICE`, ingresar `address` y `address_notes` obligatorios. El sistema suma el recargo (`home_service_surcharge`) al total visible y aplica los buffers `travel_buffer_before_min` / `after_min` al validar disponibilidad y persistir `occupied_range`.
  - **Precondiciones:** Al menos un servicio seleccionado permite domicilio.
  - **Flujo Alterno / Errores:** Domicilio seleccionado sin dirección → `422 Unprocessable Entity`.

- **RF-24 (HU-24) — Comprobante de Reserva y Agregar a Calendario:**
  - **Regla de Negocio:** Tras confirmar (`201 Created`), retorna código de reserva, sede, dirección/Maps, barbero, servicios, valor total, enlace de gestión (`cancel_token`) y genera enlace Google Calendar + descarga de archivo `.ics` RFC 5545.
  - **Precondiciones:** Cita creada exitosamente.
  - **Flujo Alterno / Errores:** N/A.

- **RF-25 (HU-25) — Cancelación o Reprogramación por Enlace Único:**
  - **Regla de Negocio:** Cada cita tiene un `cancel_token` único (UUIDv4/criptográfico). El cliente accede a `/r/{token}` para cancelar o reprogramar siempre que `now() <= start_at - min_cancellation_hours` (configurado por la sede, ej. 2 horas). Reprogramar ejecuta validación atómica de disponibilidad y actualiza/reemplaza el `occupied_range`.
  - **Precondiciones:** Token válido y cita en estado `CONFIRMED` o `PENDING`.
  - **Flujo Alterno / Errores:** Fuera de ventana de anticipación → `422 Unprocessable Entity` (`CANCELLATION_WINDOW_CLOSED`) indicando contactar al local; cita ya completada/cancelada → `409 Conflict`.

- **RF-26 (HU-26) — Control de Inasistencias / No-Show:**
  - **Regla de Negocio:** Cada `Client` acumula `no_show_count` por `organization_id`. Cuando `no_show_count >= max_no_shows_allowed` (configurable por sede, ej. 2), el sistema marca `requires_deposit = true` y restringe nuevas reservas públicas sin abono previo (o requiere aprobación/pago del depósito si la pasarela está configurada).
  - **Precondiciones:** Política de No-Show habilitada en la `Organization`.
  - **Flujo Alterno / Errores:** Cliente restringido intenta reservar sin abono → `402 Payment Required` (`DEPOSIT_REQUIRED_NO_SHOW`).

---

### 3.4 Módulo 4: Operación Diaria, Agenda y Atención en Silla (`RF-27` a `RF-35`)

- **RF-27 (HU-27) — Vista de Agenda Diaria por Columnas:**
  - **Regla de Negocio:** Endpoint optimizado para `OWNER` que retorna para una `branch_id` y fecha dada todos los barberos activos asignados a esa sede, sus bloques horarios, `time_blocks` y `appointments` con color por estado.
  - **Precondiciones:** Rol `OWNER`.
  - **Flujo Alterno / Errores:** Sede no pertenece a la organización → `403 Forbidden`.

- **RF-28 (HU-28) — Filtro de Agenda por Barbero:**
  - **Regla de Negocio:** El `BARBER` consulta su propia agenda diaria o semanal cronológica filtrada automáticamente por su `barber_id` del JWT, aplicando enmascaramiento de teléfonos.
  - **Precondiciones:** Rol `BARBER`.
  - **Flujo Alterno / Errores:** Intento de consultar agenda de otro barbero → `403 Forbidden`.

- **RF-29 (HU-29) — Turno Rápido / Walk-in:**
  - **Regla de Negocio:** Permite crear una cita inmediata (`is_walk_in = true`) en menos de 10 segundos: cliente (opcionalmente "Cliente Walk-in" o nombre/teléfono), servicio(s), barbero (o primer barbero libre ahora) y hora de inicio `now()` redondeada o siguiente hueco inmediato. Respeta la restricción `EXCLUDE USING gist`.
  - **Precondiciones:** Rol `OWNER` o `BARBER`.
  - **Flujo Alterno / Errores:** Ningún barbero libre en este instante → `409 Conflict` mostrando próximo slot disponible.

- **RF-30 (HU-30) — Cambio de Estado de Cita (Máquina de Estados):**
  - **Regla de Negocio:** Transiciones válidas:
    - `PENDING` → `CONFIRMED` | `CANCELLED`
    - `CONFIRMED` → `IN_PROGRESS` | `NO_SHOW` | `CANCELLED`
    - `IN_PROGRESS` → `COMPLETED` | `CANCELLED`
    - Si pasa a `NO_SHOW`, incrementa atómicamente `clients.no_show_count`. Si pasa a `CANCELLED`, libera inmediatamente el `occupied_range` para nuevas reservas y exige registro en `audit_logs`.
  - **Precondiciones:** Rol `OWNER` o `BARBER` asignado.
  - **Flujo Alterno / Errores:** Transición inválida (ej. `COMPLETED` → `PENDING`) → `409 Conflict` (`INVALID_STATUS_TRANSITION`).

- **RF-31 (HU-31) — Reasignación Individual de Cita:**
  - **Regla de Negocio:** Permite al `OWNER` mover una cita a otra hora y/o a otro `barber_id` de la misma sede. Valida disponibilidad atómica con `EXCLUDE USING gist` y registra el cambio en `audit_logs`.
  - **Precondiciones:** Rol `OWNER`, cita no `COMPLETED` ni `CANCELLED`.
  - **Flujo Alterno / Errores:** Nuevo horario/barbero ocupado → `409 Conflict` (`SLOT_ALREADY_BOOKED`).

- **RF-32 (HU-32) — Reasignación Masiva por Ausencia de Barbero:**
  - **Regla de Negocio:** Dado un `barber_id` y una fecha, lista todas sus citas activas del día y permite reasignarlas en lote a otros barberos compatibles (transacción individual por cita o atómica con reporte de éxitos/conflictos) y generar enlaces de notificación por WhatsApp/correo a los clientes afectados.
  - **Precondiciones:** Rol `OWNER`.
  - **Flujo Alterno / Errores:** Si alguna cita no tiene reemplazo libre, retorna el detalle parcial o aborta según modo seleccionado (`409 Conflict`).

- **RF-33 (HU-33) — Pasaporte de Estilo del Cliente:**
  - **Regla de Negocio:** Registro histórico por `client_id` con `barber_id`, `appointment_id` (opcional), `technical_notes` (texto libre), `photo_url` (almacenada en Object Storage S3/R2 con URL firmada/pública controlada) y `created_at`. Visible para cualquier barbero de la misma `Organization`.
  - **Precondiciones:** Rol `OWNER` o `BARBER`.
  - **Flujo Alterno / Errores:** Imagen excede 5 MB o formato inválido → `413` / `415`.

- **RF-34 (HU-34) — Historial del Cliente:**
  - **Regla de Negocio:** Agrega métricas del cliente dentro de la `Organization`: total de visitas `COMPLETED`, `no_show_count`, barbero más frecuente, fecha de última visita y listado de pasaportes de estilo.
  - **Precondiciones:** Rol `OWNER` o `BARBER` (con teléfono enmascarado para `BARBER`).
  - **Flujo Alterno / Errores:** Cliente no existe en el tenant → `404 Not Found`.

- **RF-35 (HU-35) — Pantalla de Sala de Espera (TV / Tablet):**
  - **Regla de Negocio:** Vista de solo lectura (`/tv/{branch_slug}` o token de pantalla) que muestra citas del día en estado `IN_PROGRESS` ("En atención") y próximas `CONFIRMED` ("Siguiente en turno"), mostrando únicamente primer nombre + inicial del apellido (ej. "Carlos M.") y nombre del barbero, sin teléfonos ni datos sensibles. Auto-refresco cada 15s (o SSE).
  - **Precondiciones:** Token/slug de pantalla válido de sede activa.
  - **Flujo Alterno / Errores:** Sede suspendida → muestra pantalla neutra de bienvenida.

---

### 3.5 Módulo 5: Caja, Vales, Inventario y Liquidación (`RF-36` a `RF-44`)

- **RF-36 (HU-36) — Cobro de Cita y Congelamiento de Comisión:**
  - **Regla de Negocio:** Al cobrar una cita (y pasarla a `COMPLETED` si aún estaba `IN_PROGRESS`), se crea un `Payment` inmutable y se congelan en `appointment_items` (y/o `commission_ledger`) los valores exactos del momento: `price_charged`, `commission_rate_applied` y `barber_commission_amount`. Cambios futuros en tarifas o porcentajes del barbero **nunca** alteran cobros pasados.
  - **Precondiciones:** Cita no cobrada previamente.
  - **Flujo Alterno / Errores:** Intento de doble cobro sobre la misma cita → `409 Conflict` (`APPOINTMENT_ALREADY_PAID`).

- **RF-37 (HU-37) — Pagos Mixtos y Propinas:**
  - **Regla de Negocio:** Un `Payment` soporta múltiples `payment_splits` (ej. `CASH` \$20.000 + `NEQUI` \$25.000) cuya suma debe igualar `service_total + product_total + tip_amount`. La `tip_amount` se asigna **100% al barbero** y se excluye de la base sobre la cual se calcula el porcentaje de comisión del negocio.
  - **Precondiciones:** Suma de splits == total a pagar.
  - **Flujo Alterno / Errores:** Descuadre entre suma de métodos y total → `422 Unprocessable Entity` (`PAYMENT_SPLIT_MISMATCH`).

- **RF-38 (HU-38) — Registro de Vales / Adelantos a Barberos:**
  - **Regla de Negocio:** Registra un `barber_advance` (`barber_id`, `branch_id`, `amount > 0`, `reason`, `issued_by`, `issued_at`). Impacta la caja física (egreso) y se descuenta automáticamente en la liquidación de comisiones del rango correspondiente.
  - **Precondiciones:** Rol `OWNER`.
  - **Flujo Alterno / Errores:** Monto <= 0 → `422 Unprocessable Entity`.

- **RF-39 (HU-39) — Venta Rápida de Productos:**
  - **Regla de Negocio:** Permite vender productos del inventario vinculados a una cita o de forma independiente (venta en mostrador). Descuenta `stock_quantity` de forma atómica (`UPDATE products SET stock_quantity = stock_quantity - qty WHERE id = :id AND stock_quantity >= qty`), registra `price_charged`, `cost_snapshot` y comisión si aplica.
  - **Precondiciones:** Producto activo y stock suficiente.
  - **Flujo Alterno / Errores:** Stock insuficiente → `409 Conflict` (`INSUFFICIENT_STOCK`).

- **RF-40 (HU-40) — Control Básico de Inventario:**
  - **Regla de Negocio:** CRUD de productos por sede (`name`, `sku`, `sale_price`, `unit_cost`, `stock_quantity`, `min_stock_alert`). Cuando `stock_quantity <= min_stock_alert`, el producto aparece marcado con alerta de bajo stock en el panel del `OWNER`.
  - **Precondiciones:** Rol `OWNER`.
  - **Flujo Alterno / Errores:** Precio o stock inicial negativo → `422 Unprocessable Entity`.

- **RF-41 (HU-41) — Registro de Gastos Operativos:**
  - **Regla de Negocio:** Registra `expenses` por sede (`category`, `description`, `amount > 0`, `payment_method`, `expense_date`, `recorded_by`) para restarlos en el cálculo de utilidad neta y cierre de caja.
  - **Precondiciones:** Rol `OWNER`.
  - **Flujo Alterno / Errores:** Monto <= 0 → `422 Unprocessable Entity`.

- **RF-42 (HU-42) — Liquidación de Comisiones por Rango:**
  - **Regla de Negocio:** Calcula por barbero en un rango `[from_date, to_date]` (en TZ de sede):
    $$\text{Saldo Neto} = \sum \text{barber\_commission\_amount} + \sum \text{tip\_amount} - \sum \text{barber\_advances}$$
    Permite exportar/guardar un snapshot de liquidación (`barber_settlements`) marcando los ítems/vales incluidos como liquidados para evitar doble pago.
  - **Precondiciones:** Rol `OWNER`, `from_date <= to_date`.
  - **Flujo Alterno / Errores:** Rango invertido → `422 Unprocessable Entity`.

- **RF-43 (HU-43) — Transparencia de Ganancias para el Barbero:**
  - **Regla de Negocio:** El `BARBER` consulta en solo lectura su producción del día, acumulado de la semana en curso, propinas ganadas e historial detallado de vales solicitados.
  - **Precondiciones:** Rol `BARBER`.
  - **Flujo Alterno / Errores:** Intento de ver ganancias de otro barbero → `403 Forbidden`.

- **RF-44 (HU-44) — Cierre de Caja Diario:**
  - **Regla de Negocio:** Compara por método de pago (`CASH`, `CARD`, `TRANSFER/NEQUI`) el saldo esperado (`ingresos - vales en efectivo - gastos en efectivo`) contra `counted_cash` ingresado por el `OWNER`, calculando `difference_amount` (`counted - expected`) y guardando el cierre inmutable del día con notas.
  - **Precondiciones:** Rol `OWNER`.
  - **Flujo Alterno / Errores:** Ya existe cierre cerrado para esa sede y fecha → `409 Conflict` (`CASH_REGISTER_ALREADY_CLOSED`).

---

### 3.6 Módulo 6: Notificaciones, Fidelización y Retención (`RF-45` a `RF-48`)

- **RF-45 (HU-45) — Confirmación Automática por Correo:**
  - **Regla de Negocio:** Si el cliente proporciona correo (opcional en reserva o registrado) o cuando el sistema procesa eventos de creación/cancelación, encola el envío asíncrono de correo transaccional (usando Virtual Threads / cola de eventos) con detalles de la cita y enlace de cancelación. No bloquea la respuesta HTTP de la reserva si el proveedor SMTP tarda.
  - **Precondiciones:** Correo válido del destinatario.
  - **Flujo Alterno / Errores:** Fallo SMTP se registra en log de reintentos sin revertir la cita creada.

- **RF-46 (HU-46) — Recordatorio por WhatsApp en 1 Clic:**
  - **Regla de Negocio:** Genera en UI/backend un enlace `https://wa.me/{phone}?text={url_encoded_message}` prearmado con nombre del cliente, hora, sede y barbero. Para `OWNER` funciona directo; si el usuario es `BARBER`, la visibilidad está sujeta a la política de privacidad (`HU-06`).
  - **Precondiciones:** Cita próxima en estado `CONFIRMED`.
  - **Flujo Alterno / Errores:** N/A (sin costo de API).

- **RF-47 (HU-47) — Recordatorios Automáticos Programados (Plan Pro+):**
  - **Regla de Negocio:** Job programado (cron cada 10 min) consulta citas `CONFIRMED` cuyo `start_at` esté entre `now() + 1h50m` y `now() + 2h10m`, pertenecientes a `Organization` con plan `PRO` o `MULTI_BRANCH` y flag `reminder_sent_at IS NULL`. Marca `reminder_sent_at` tras despacho exitoso para garantizar idempotencia.
  - **Precondiciones:** Plan `PRO` o `MULTI_BRANCH` activo.
  - **Flujo Alterno / Errores:** Plan `BASIC` omite envío automático.

- **RF-48 (HU-48) — Lista de Reactivación de Clientes (> 30 días):**
  - **Regla de Negocio:** Consulta por `organization_id` clientes cuya última cita `COMPLETED` ocurrió hace más de 30 días y no tienen citas futuras `CONFIRMED`/`PENDING`. Expone botón de WhatsApp directo para `OWNER` con mensaje de invitación.
  - **Precondiciones:** Rol `OWNER`.
  - **Flujo Alterno / Errores:** Lista vacía si todos los clientes son recientes.

---

### 3.7 Módulo 7: Monetización SaaS y Panel SuperAdmin (`RF-49` a `RF-54`)

- **RF-49 (HU-49) — Periodo de Prueba Automático (14 Días):**
  - **Regla de Negocio:** Toda `Organization` creada en `RF-01` inicia con `Subscription` en estado `TRIAL`, `trial_ends_at = now() + 14 days`, acceso completo sin requerir tarjeta de crédito.
  - **Precondiciones:** Registro exitoso (`RF-01`).
  - **Flujo Alterno / Errores:** N/A.

- **RF-50 (HU-50) — Gestión de Planes y Checkout Local:**
  - **Regla de Negocio:** El `OWNER` visualiza su plan actual, días restantes y puede iniciar checkout en periodicidad `MONTHLY`, `QUARTERLY` o `ANNUAL` mediante Wompi o MercadoPago (tarjeta, Nequi, PSE). El webhook firmado de la pasarela activa la suscripción de forma idempotente (`external_transaction_id` único).
  - **Precondiciones:** Rol `OWNER`.
  - **Flujo Alterno / Errores:** Firma HMAC/SHA256 del webhook inválida → `401 Unauthorized`; evento duplicado → `200 OK` (idempotente sin duplicar cobro/extensión).

- **RF-51 (HU-51) — Bloqueo Gradual por Mora:**
  - **Regla de Negocio:** Máquina de estados de suscripción ejecutada por job diario:
    1. `TRIAL` / `ACTIVE` vence → pasa a `PAST_DUE` (muestra banner de alerta de pago al `OWNER`, agenda pública sigue operando durante **3 días de gracia**).
    2. `now() > grace_ends_at` → pasa a `SUSPENDED` (bloquea creación de nuevas reservas en `/{slug}` retornando estado de suspensión y limita `/app/*` a la pantalla de facturación/pago).
  - **Precondiciones:** Suscripción vencida sin pago confirmado.
  - **Flujo Alterno / Errores:** Pago confirmado via webhook o activación manual restaura inmediatamente a `ACTIVE`.

- **RF-52 (HU-52) — Panel Global de SuperAdmin:**
  - **Regla de Negocio:** Dashboard exclusivo para `SUPERADMIN` con KPIs globales: total barberías registradas, activas vs. en prueba vs. suspendidas, total de citas procesadas y **MRR** (Monthly Recurring Revenue normalizado: mensual / 1, trimestral / 3, anual / 12).
  - **Precondiciones:** Rol `SUPERADMIN`.
  - **Flujo Alterno / Errores:** Acceso por `OWNER` o `BARBER` → `403 Forbidden`.

- **RF-53 (HU-53) — Activación, Extensión y Suspensión Manual:**
  - **Regla de Negocio:** El `SUPERADMIN` puede extender `trial_ends_at` (+N días), activar manualmente una suscripción por acuerdo comercial o suspender/reactivar un tenant registrando motivo obligatorio en `audit_logs`.
  - **Precondiciones:** Rol `SUPERADMIN`.
  - **Flujo Alterno / Errores:** Motivo vacío → `422 Unprocessable Entity`.

- **RF-54 (HU-54) — Métricas de Adopción por Inquilino (Últimos 7 Días):**
  - **Regla de Negocio:** Reporte tabular ordenable para `SUPERADMIN` que muestra por cada `Organization`: citas creadas en los últimos 7 días, fecha de última cita, estado de suscripción y flag de riesgo de abandono (`churn_risk = true` si citas 7d == 0 tras > 3 días desde registro).
  - **Precondiciones:** Rol `SUPERADMIN`.
  - **Flujo Alterno / Errores:** N/A.

---

## 4. Requerimientos No Funcionales (`RNF`)

| ID | Categoría | Requerimiento Cuantificable y Criterio de Verificación |
| :--- | :--- | :--- |
| **RNF-01** | **Concurrencia y Consistencia** | El motor de reservas debe soportar **>= 200 peticiones concurrentes/segundo** sobre el mismo barbero/franja garantizando **0% de dobles reservas** mediante restricción `EXCLUDE USING gist` en PostgreSQL 16 (`btree_gist`) y **Virtual Threads** (`spring.threads.virtual.enabled=true`) en Java 21. |
| **RNF-02** | **Latencia Página Pública** | En `/{slug}` (dispositivos móviles 4G), el **LCP** debe ser **<= 1.8 s** y el tiempo de respuesta **p95** del endpoint de disponibilidad (`GET /api/public/branches/{branchId}/availability`) **<= 150 ms** usando caché en Redis 7 para catálogo y perfiles públicos (TTL 5 min, invalidado por eventos). |
| **RNF-03** | **Seguridad Multi-Tenant** | **100%** de las tablas con datos de negocio incluyen `organization_id NOT NULL` indexado. Todo endpoint bajo `/api/app/*` valida el `TenantContext` derivado del JWT. Cero fugas entre inquilinos verificadas mediante tests de integración cruzados. |
| **RNF-04** | **Privacidad (PII)** | Para el rol `BARBER`, el 100% de respuestas JSON enmascara teléfonos de clientes (`+XX XXX *** XXXX`). Contraseñas almacenadas con BCrypt (factor >= 10). Cookies de sesión en Next.js BFF con flags `HttpOnly`, `Secure` (producción) y `SameSite=Lax`. |
| **RNF-05** | **Idempotencia** | Los webhooks de Wompi/MercadoPago (`/api/webhooks/*`) y las operaciones de cobro/reserva deben ser idempotentes mediante clave única (`provider_event_id` / `Idempotency-Key`), evitando cargos o registros duplicados ante reintentos de red. |
| **RNF-06** | **Manejo Temporal (UTC)** | Todas las columnas temporales en PostgreSQL usan `TIMESTAMPTZ` en **UTC estricto**. La conversión a hora local se realiza únicamente usando el identificador IANA de cada `Branch` (`America/Bogota`, `America/Mexico_City`, etc.). |
| **RNF-07** | **Inmutabilidad Financiera e Integridad** | Los registros de `payments`, `payment_splits`, `barber_advances`, `audit_logs` y los snapshots de `price_charged` / `barber_commission_amount` son inmutables tras su emisión (sin `DELETE` físico). |
| **RNF-08** | **Disponibilidad y Observabilidad** | Disponibilidad objetivo **99.5%** mensual. Endpoints `/actuator/health` y `/actuator/prometheus` habilitados; logs estructurados JSON con `traceId` y `organizationId` (sin loguear PII ni tokens). |
| **RNF-09** | **Rate Limiting** | Endpoints públicos de reserva y recuperación de contraseña protegidos con límite por IP/teléfono en Redis (máx. 20 req/min en reservas y 3 req/15 min en recuperación de contraseña), retornando `429 Too Many Requests`. |
