# Documento de Arquitectura de Software — SaaS Barberías Multi-Tenant

**Versión:** 1.0.0  
**Stack Principal:** Java 21 (Virtual Threads) + Spring Boot 3.4+ (Hexagonal / DDD Táctico) | PostgreSQL 16 + Flyway + Redis 7 | Next.js 15+ (App Router) + TypeScript  
**Documentos Relacionados:** [`srs.md`](../02-srs/srs.md) | [`historias-de-usuario.md`](../01-historias-usuario/historias-de-usuario.md)

---

## 1. Visión Arquitectónica y Bounded Contexts

El sistema se diseña como un **Monolito Modular** sobre Java 21 y Spring Boot 3.4+ siguiendo **Arquitectura Hexagonal (Ports & Adapters)** y **DDD Táctico**, organizado en 4 Bounded Contexts con fronteras estrictas y comunicación desacoplada por eventos de dominio internos:

1. **`identity`**: Organizaciones (`Organization`), Sedes (`Branch`), Usuarios (`User`), Barberos (`Barber`), Roles (`SUPERADMIN`, `OWNER`, `BARBER`), autenticación JWT, recuperación de contraseña, personalización pública y bitácora de auditoría (`AuditLog`).
2. **`scheduling`**: Servicios, Combos, Horarios laborales, Barberos flotantes, Bloqueos, Servicio a domicilio con buffer, Clientes sin login (`Client`), Pasaporte de estilo, Citas (`Appointment`), Walk-in, Sala de espera, Notificaciones y Reactivación.
3. **`finance`**: Cobros (`Payment`), Pagos divididos (`PaymentSplit`), Propinas, Congelamiento de comisiones, Vales/Adelantos (`BarberAdvance`), Inventario y venta de productos, Gastos operativos, Liquidaciones y Cierre de caja diario.
4. **`billing`**: Planes (`Básico`, `Pro`, `Multi-Sede`), Suscripciones (`Subscription`), Trial 14 días, Bloqueo gradual por mora (`PAST_DUE` → `SUSPENDED`), Webhooks de Wompi/MercadoPago, Dashboard MRR y métricas de adopción SuperAdmin.

---

## 2. Diagramas de Arquitectura (Mermaid)

### 2.1 Diagrama C4 — Contexto del Sistema

```mermaid
flowchart LR
    Client["Cliente Final (Sin Login)\nWeb Móvil /[slug] y /r/[token]"]
    Owner["Dueño / Recepcionista (OWNER)\nPanel Web y Sala de Espera TV"]
    Barber["Barbero (BARBER)\nApp Web Móvil"]
    SuperAdmin["Fundador / Soporte (SUPERADMIN)\nPanel Global SaaS"]

    SaaS["Plataforma SaaS Barberías\n(Next.js 15 + Spring Boot 3.4)"]

    Wompi["Wompi / MercadoPago\n(Pasarelas Locales + Webhooks)"]
    SMTP["Proveedor Email Transaccional\n(SMTP / Resend / SES)"]
    Storage["Object Storage S3/R2\n(Logos y Fotos Pasaporte Estilo)"]
    WhatsApp["WhatsApp\n(wa.me 1-Clic / Cloud API Pro)"]

    Client -->|"Reserva cita, cancela, ve comprobante"| SaaS
    Owner -->|"Gestiona agenda, caja, vales, inventario, plan"| SaaS
    Barber -->|"Consulta agenda, walk-in, estilo, ganancias"| SaaS
    SuperAdmin -->|"Monitorea MRR, adopción y gestiona tenants"| SaaS

    SaaS -->|"Checkout y verificación de firma"| Wompi
    Wompi -->|"Webhook pago confirmado (HTTPS)"| SaaS
    SaaS -->|"Confirmaciones y recuperación"| SMTP
    SaaS -->|"Carga y lectura de imágenes"| Storage
    SaaS -->|"Enlaces wa.me / Recordatorios 2h"| WhatsApp
```

### 2.2 Diagrama C4 — Contenedores

```mermaid
flowchart TD
    Browser["Navegador Web / Móvil / TV Local"]

    subgraph NextJS["Contenedor Frontend + BFF Ligero (Next.js 15 App Router)"]
        AppRouter["App Router Pages\n/[slug], /app/*, /admin/*, /tv/*"]
        BFF["Route Handlers BFF (/api/auth/*)\nCookies HttpOnly + Secure + SameSite=Lax"]
    end

    subgraph Backend["Contenedor API Backend (Java 21 + Spring Boot 3.4+ Virtual Threads)"]
        Security["Spring Security + TenantContext\nJWT Filter + SubscriptionGuard + PhoneMasking"]
        BC_Identity["BC: identity"]
        BC_Scheduling["BC: scheduling"]
        BC_Finance["BC: finance"]
        BC_Billing["BC: billing"]
        EventBus["Spring ApplicationEventPublisher\n(@TransactionalEventListener AFTER_COMMIT)"]
    end

    PG[("PostgreSQL 16 (UTC estricto)\nbtree_gist + EXCLUDE USING gist + Flyway")]
    Redis[("Redis 7\nCaché perfiles/slots + Rate Limiting")]
    S3[("Object Storage S3/R2")]

    Browser -->|"HTTPS"| AppRouter
    Browser -->|"Login / Refresh / Logout"| BFF
    AppRouter -->|"Server Components / TanStack Query"| BFF
    BFF -->|"REST + Bearer JWT (Red interna)"| Security
    AppRouter -->|"REST Público /[slug]"| Security

    Security --> BC_Identity
    Security --> BC_Scheduling
    Security --> BC_Finance
    Security --> BC_Billing

    BC_Identity <--> EventBus
    BC_Scheduling <--> EventBus
    BC_Finance <--> EventBus
    BC_Billing <--> EventBus

    BC_Identity --> PG
    BC_Scheduling --> PG
    BC_Finance --> PG
    BC_Billing --> PG

    BC_Scheduling --> Redis
    BC_Identity --> Redis
    BC_Identity --> S3
    BC_Scheduling --> S3
```

### 2.3 Estructura Hexagonal por Bounded Context

Cada Bounded Context sigue exactamente las mismas capas concéntricas, prohibiendo dependencias desde `domain` hacia `application` o `adapters`.

```mermaid
flowchart LR
    subgraph Inbound["Adapters In (Primarios)"]
        REST["REST Controllers\n(@RestController + OpenAPI)"]
        Webhook["Webhook Controllers\n(Wompi / MercadoPago)"]
        Cron["Scheduled Jobs\n(@Scheduled Virtual Threads)"]
        Listener["Internal Event Listeners"]
    end

    subgraph App["Application Layer"]
        UseCases["Use Cases / Command & Query Handlers\n(@Transactional)"]
        PortsIn["Ports In (Interfaces de Casos de Uso)"]
        PortsOut["Ports Out (Repository, Cache, Storage, Mailer)"]
    end

    subgraph Domain["Domain Layer (Java Puro - Sin Spring/JPA)"]
        Aggregates["Entities, Aggregates & Value Objects\n(Money, TimeSlot, CommissionRule)"]
        DomainEvents["Domain Events\n(AppointmentBooked, PaymentCompleted)"]
        DomainSvc["Domain Services\n(AvailabilityCalculator, CommissionCalculator)"]
    end

    subgraph Outbound["Adapters Out (Secundarios)"]
        JPA["PostgreSQL JPA / JDBC Adapters"]
        RedisAdp["Redis Cache & Lock Adapter"]
        EmailAdp["SMTP / Email Adapter"]
        S3Adp["S3 / R2 Storage Adapter"]
    end

    REST --> PortsIn
    Webhook --> PortsIn
    Cron --> PortsIn
    Listener --> PortsIn
    PortsIn -.-> UseCases
    UseCases --> Domain
    UseCases --> PortsOut
    JPA -.-> PortsOut
    RedisAdp -.-> PortsOut
    EmailAdp -.-> PortsOut
    S3Adp -.-> PortsOut
```

### 2.4 Secuencia: Reserva Concurrente (`EXCLUDE USING gist`) y Webhook de Pago

```mermaid
sequenceDiagram
    autonumber
    participant C1 as Cliente A (Móvil)
    participant C2 as Cliente B (Móvil)
    participant API as SchedulingController + UseCase
    participant PG as PostgreSQL 16 (btree_gist)
    participant Bus as Domain Event Bus
    participant Mail as Email Adapter (Virtual Thread)

    par Solicitud simultánea mismo barbero y hora
        C1->>API: POST /api/public/branches/{id}/appointments
        C2->>API: POST /api/public/branches/{id}/appointments
    end

    API->>PG: Validar Tenant activo (not SUSPENDED) y No-Show
    API->>PG: INSERT INTO appointments (barber_id, occupied_range [inicio-buffer, fin+buffer])
    Note over PG: Restricción EXCLUDE USING gist<br/>(barber_id WITH =, occupied_range WITH &&)
    PG-->>API: Cliente A: 1 row inserted (COMMIT)
    PG-->>API: Cliente B: ERROR 23P01 exclusion_violation

    API-->>C1: 201 Created (Comprobante + cancel_token + .ics)
    API->>Bus: Publish AppointmentBookedEvent
    Bus--)Mail: Enviar correo confirmación asíncrono

    API->>PG: Consultar hasta 3 nearby_slots disponibles para Cliente B
    API-->>C2: 409 Conflict (SLOT_ALREADY_BOOKED + nearby_slots[])

    Note over C1,Mail: --- Flujo Asíncrono Webhook Suscripción (Wompi / MercadoPago) ---
    participant GW as Pasarela (Wompi/MP)
    participant WH as BillingWebhookController
    participant BillPG as PostgreSQL (billing)

    GW->>WH: POST /api/webhooks/wompi (Firma HMAC + event_id)
    WH->>WH: Validar firma HMAC-SHA256
    alt Firma inválida
        WH-->>GW: 401 Unauthorized
    else Firma válida
        WH->>BillPG: INSERT INTO payment_webhook_events (provider_event_id) ON CONFLICT DO NOTHING
        alt Evento ya procesado
            WH-->>GW: 200 OK (Idempotente)
        else Evento nuevo
            WH->>BillPG: Actualizar Subscription -> ACTIVE + period_end + AuditLog
            WH-->>GW: 200 OK
        end
    end
```

---

## 3. Estructura de Paquetes (Backend Java 21) y Carpetas (Frontend Next.js 15)

### 3.1 Backend: `com.barberia.saas`

```text
backend/
└── src/main/java/com/barberia/saas/
    ├── BarberiaSaasApplication.java
    ├── shared/                              # Kernel compartido (sin lógica de negocio específica)
    │   ├── domain/                          # Value Objects (Money, TenantId, AuditEvent) y excepciones base
    │   ├── security/                        # TenantContext, JwtAuthFilter, SubscriptionGuard, PhoneMaskingSerializer
    │   ├── web/                             # GlobalExceptionHandler (RFC 7807 ProblemDetail), OpenAPI config
    │   └── persistence/                     # Configuración UTC, Flyway, Auditoría base
    ├── identity/
    │   ├── domain/model/                    # Organization, Branch, User, Barber, AuditLog
    │   ├── application/
    │   │   ├── port/in/                     # RegisterTenantUseCase, LoginUseCase, ManageBranchesUseCase...
    │   │   ├── port/out/                    # OrganizationRepository, UserRepository, StoragePort...
    │   │   └── service/                     # Implementaciones @Service @Transactional
    │   └── adapter/
    │       ├── in/web/                      # AuthController, OrganizationController, BranchController
    │       └── out/persistence/             # JPA Entities + Spring Data + Mappers
    ├── scheduling/
    │   ├── domain/
    │   │   ├── model/                       # Service, Combo, WorkSchedule, TimeBlock, Client, StylePassport, Appointment
    │   │   ├── service/                     # AvailabilityCalculator, BarberAutoAssigner
    │   │   └── event/                       # AppointmentBookedEvent, AppointmentCancelledEvent, NoShowRecordedEvent
    │   ├── application/
    │   │   ├── port/in/                     # BookAppointmentUseCase, WalkInUseCase, ReassignMassivelyUseCase...
    │   │   ├── port/out/                    # AppointmentRepository, SlotCachePort, NotificationPort...
    │   │   └── service/
    │   └── adapter/
    │       ├── in/web/                      # PublicBookingController, AgendaController, WaitingRoomController
    │       ├── in/job/                      # ProReminderScheduler (@Scheduled)
    │       └── out/                         # PostgresAppointmentAdapter, RedisSlotCacheAdapter, EmailAdapter
    ├── finance/
    │   ├── domain/
    │   │   ├── model/                       # Payment, PaymentSplit, BarberAdvance, Product, Expense, CashRegisterClose
    │   │   └── service/                     # CommissionFreezeCalculator, SettlementCalculator
    │   ├── application/
    │   │   ├── port/in/                     # CheckoutAppointmentUseCase, RecordAdvanceUseCase, CloseCashRegisterUseCase...
    │   │   ├── port/out/                    # PaymentRepository, ProductRepository...
    │   │   └── service/
    │   └── adapter/
    │       ├── in/web/                      # PosCheckoutController, InventoryController, SettlementController
    │       └── out/persistence/
    └── billing/
        ├── domain/model/                    # Plan, Subscription, SubscriptionInvoice, WebhookEvent
        ├── application/
        │   ├── port/in/                     # CreateCheckoutUseCase, ProcessWebhookUseCase, SuperAdminMetricsUseCase...
        │   ├── port/out/                    # SubscriptionRepository, PaymentGatewayPort
        │   └── service/
        └── adapter/
            ├── in/web/                      # BillingController, WebhookController, SuperAdminController
            ├── in/job/                      # SubscriptionGracePeriodJob
            └── out/gateway/                 # WompiAdapter, MercadoPagoAdapter
```

### 3.2 Frontend: Next.js 15+ (App Router)

```text
frontend/
├── openapi/
│   └── schema.d.ts                          # Generado automáticamente con `openapi-typescript`
└── src/
    ├── app/
    │   ├── (public)/
    │   │   ├── [slug]/page.tsx              # Página pública móvil de reservas (SSR + hidratación rápida)
    │   │   ├── r/[token]/page.tsx           # Cancelación / reprogramación por enlace único
    │   │   └── tv/[slug]/page.tsx           # Pantalla de sala de espera (TV / Tablet)
    │   ├── (auth)/
    │   │   ├── login/page.tsx
    │   │   ├── register/page.tsx            # Onboarding < 2 minutos
    │   │   └── reset-password/page.tsx
    │   ├── app/                             # Panel protegido OWNER y BARBER
    │   │   ├── layout.tsx                   # Selector de Sede + Guard de rol y estado de suscripción
    │   │   ├── agenda/page.tsx              # Vista por columnas (OWNER)
    │   │   ├── mi-agenda/page.tsx           # Vista cronológica móvil (BARBER)
    │   │   ├── clientes/page.tsx            # Historial, pasaporte de estilo, reactivación >30d
    │   │   ├── caja/page.tsx                # Cobro mixto, propinas, vales, gastos, cierre diario
    │   │   ├── inventario/page.tsx          # Catálogo, stock y alertas
    │   │   ├── liquidacion/page.tsx         # Liquidación comisiones (OWNER) / Mis ganancias (BARBER)
    │   │   └── configuracion/page.tsx       # Servicios, combos, barberos, horarios, domicilio, suscripción
    │   ├── admin/                           # Panel exclusivo SUPERADMIN
    │   │   ├── page.tsx                     # Dashboard MRR, activas vs trial
    │   │   └── tenants/page.tsx             # Adopción 7d, activar/extender/suspender manual
    │   └── api/auth/                        # BFF Ligero: login, refresh, logout (set/clear HttpOnly Cookies)
    ├── features/                            # Módulos por dominio funcional (components, hooks, schemas Zod)
    │   ├── booking/
    │   ├── agenda/
    │   ├── clients/
    │   ├── finance/
    │   ├── billing/
    │   └── superadmin/
    └── shared/
        ├── api/                             # Cliente fetch tipado con schema.d.ts + TanStack Query Provider
        ├── ui/                              # Componentes base shadcn/ui + Tailwind CSS
        └── lib/                             # Formateo moneda local, fechas IANA timezone, helpers wa.me
```

---

## 4. Seguridad Multi-Tenant, Eventos y Convenciones del Equipo

### 4.1 Estrategia de Seguridad Multi-Tenant

1. **`TenantContext` (ThreadLocal / ScopedValue en Java 21):** Poblado en cada request por `JwtAuthenticationFilter` (extrae `userId`, `organizationId`, `role`, `barberId` del JWT verificado). Para rutas públicas `/api/public/**`, un `PublicTenantResolver` resuelve `organization_id` únicamente a partir del `slug` o `branchId` público. Limpieza obligatoria en bloque `finally`.
2. **Aislamiento en Persistencia:** Ningún endpoint `/api/app/**` acepta `organizationId` desde el body o query param como fuente de autoridad; siempre se sobrepone el `TenantContext.getOrganizationId()`.
3. **Guards de Suscripción (`SubscriptionGuard`):** Interceptor/Aspecto que bloquea creación de reservas públicas y escrituras operativas si `subscription.status == SUSPENDED` (permitiendo únicamente lectura de facturación y checkout en `/api/app/billing/**`).
4. **Enmascaramiento PII por Rol (`PhoneMaskingSerializer`):** Serializador Jackson contextual que consulta el rol en `SecurityContextHolder`: si es `BARBER`, transforma `+573001234567` → `+57 300 *** 4567` antes de salir de la capa HTTP.
5. **BFF Ligero en Next.js:** El navegador nunca accede al JWT en `localStorage`. El Route Handler `/api/auth/login` recibe el token del backend y lo guarda en cookie `HttpOnly; Secure; SameSite=Lax`, actuando como proxy autenticado hacia Spring Boot.

### 4.2 Eventos de Dominio Internos

- Se publican dentro de la transacción de dominio mediante `ApplicationEventPublisher`.
- Los efectos secundarios no transaccionales (envío de email de confirmación `HU-45`, invalidación de caché Redis de slots, registro de métricas) escuchan con `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)` y `@Async` ejecutado sobre **Virtual Threads**.
- La auditoría crítica (`HU-08`) **sí** se ejecuta dentro de la misma transacción ACID (`REQUIRED`) para garantizar trazabilidad 100% consistente.

### 4.3 Normas de Flujo Git/PRs para el Equipo (3 Desarrolladores)

- **Protección de `main`:** Prohibido push directo a `main`. Todo cambio entra vía Pull Request con **Squash & Merge** tras aprobación de al menos 1 par y CI verde (tests + linter + build).
- **Regla Atómica:** `1 Tarea = 1 Issue = 1 Rama = 1 PR` referenciando `Closes #<issue>`.
- **Convención de Ramas:** `feat/<modulo>-<tarea>`, `fix/<modulo>-<tarea>`, `docs/<tema>`, `chore/<infra>`.
- **Conventional Commits:** `feat:`, `fix:`, `docs:`, `chore:`, `test:`, `refactor:`.
- **Propiedad y Desacople para 3 Desarrolladores:**
  - **Dev 1 (Backend Core & Scheduling):** `identity` + `scheduling` + migraciones Flyway de agenda.
  - **Dev 2 (Backend Finance & Billing):** `finance` + `billing` + webhooks Wompi/MercadoPago + auditoría.
  - **Dev 3 (Frontend Next.js & BFF):** `app/(public)`, `app/app`, `app/admin`, BFF cookies y generación `openapi-typescript`.
  - Los contratos OpenAPI (`springdoc-openapi`) se versionan en cada PR de backend para que Dev 3 regenere `schema.d.ts` sin bloqueos.
