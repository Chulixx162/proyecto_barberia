# Contrato de API REST y Plan de Ejecución por Sprints

**Versión:** 1.0.0  
**Estándar:** OpenAPI 3.1 (`springdoc-openapi`) + RFC 7807 (`ProblemDetail`) + `openapi-typescript`  
**Documentos Relacionados:** [`srs.md`](../02-srs/srs.md) | [`arquitectura.md`](../03-arquitectura/arquitectura.md) | [`modelo-datos.md`](../04-modelo-datos/modelo-datos.md)

---

## 1. Convenciones Globales de la API

- **Formato de Fechas:** ISO-8601 en **UTC estricto** (`2026-12-01T14:30:00Z`).
- **Autenticación:**
  - `/api/public/**` y `/api/webhooks/**`: Sin JWT (protegidos por validación de `slug`/`cancel_token`, rate limiting en Redis o firma HMAC-SHA256).
  - `/api/app/**`: JWT Bearer en header (inyectado por BFF Next.js desde cookie `HttpOnly`). Roles: `OWNER`, `BARBER`.
  - `/api/admin/**`: JWT Bearer exclusivo rol `SUPERADMIN`.
- **Formato de Error Estándar (RFC 7807):**

```json
{
  "type": "https://api.barberia.app/errors/slot-already-booked",
  "title": "Horario no disponible",
  "status": 409,
  "detail": "El turno seleccionado acaba de ser reservado por otro cliente.",
  "errorCode": "SLOT_ALREADY_BOOKED",
  "nearbySlots": ["2026-12-01T15:00:00Z", "2026-12-01T15:30:00Z", "2026-12-01T16:00:00Z"]
}
```

---

## 2. Especificación de Endpoints REST por Zona

### 2.1 Zona Pública (`/api/public/*`) — Sin Login (`CLIENT`, `TV`)

| Método | Endpoint | HUs | Descripción | Códigos HTTP |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/public/auth/register` | HU-01, HU-02, HU-49 | Registro de barbería + sede + `OWNER` + Trial 14d | `201`, `409`, `422` |
| `GET` | `/api/public/auth/slug-availability?slug=...` | HU-02 | Verifica disponibilidad y sugiere alternativas | `200`, `422` |
| `POST` | `/api/public/auth/login` | HU-05 | Autenticación (`OWNER`, `BARBER`, `SUPERADMIN`) | `200`, `401`, `403` |
| `POST` | `/api/public/auth/forgot-password` | HU-07 | Envía token de recuperación por correo | `202`, `429` |
| `POST` | `/api/public/auth/reset-password` | HU-07 | Restablece contraseña con token único | `200`, `400`, `422` |
| `GET` | `/api/public/tenants/{slug}` | HU-17, HU-19 | Perfil público, logo, redes, Maps y lista de sedes | `200`, `403`, `404` |
| `GET` | `/api/public/branches/{branchId}/catalog` | HU-09, HU-10, HU-11, HU-20 | Servicios, combos, barberos activos y flag domicilio | `200`, `404` |
| `GET` | `/api/public/branches/{branchId}/availability` | HU-20, HU-21, HU-23 | Slots reales (`barberId` o `ANY`, `modality`, `date`, `serviceIds`) | `200`, `422` |
| `POST` | `/api/public/branches/{branchId}/appointments` | HU-18, HU-22, HU-23, HU-24, HU-26, HU-45 | Reserva atómica sin login + `.ics` + correo | `201`, `402`, `403`, `409`, `422`, `429` |
| `GET` | `/api/public/appointments/by-token/{token}` | HU-24, HU-25 | Consulta comprobante y ventana de modificación | `200`, `404` |
| `PATCH` | `/api/public/appointments/by-token/{token}/reschedule` | HU-25 | Reprogramación atómica respetando anticipación | `200`, `409`, `422` |
| `POST` | `/api/public/appointments/by-token/{token}/cancel` | HU-25, HU-45 | Cancelación por enlace único + correo | `200`, `409`, `422` |
| `GET` | `/api/public/branches/{branchId}/waiting-room` | HU-35 | Pantalla TV/Tablet (`IN_PROGRESS` y próximos) | `200`, `404` |

#### Payloads Representativos (`/api/public/*`)

**`POST /api/public/branches/{branchId}/appointments` (Request):**

```json
{
  "clientName": "Andrés Gómez",
  "clientPhone": "+573001234567",
  "clientEmail": "andres@correo.com",
  "barberId": "ANY",
  "serviceIds": ["uuid-corte-1"],
  "comboIds": [],
  "modality": "HOME_SERVICE",
  "homeAddress": "Calle 45 #12-30 Apto 402",
  "homeAddressNotes": "Portería torre 2",
  "startAt": "2026-12-02T15:00:00Z"
}
```

**`201 Created` (Response):**

```json
{
  "appointmentId": "uuid-appt-99",
  "status": "CONFIRMED",
  "branchName": "Barbería Imperio - Norte",
  "barberName": "Mateo Ríos",
  "startAt": "2026-12-02T15:00:00Z",
  "endAt": "2026-12-02T15:45:00Z",
  "totalAmount": 45000.00,
  "homeSurchargeCharged": 10000.00,
  "cancelToken": "tk_9f8e7d6c5b4a",
  "calendarIcsUrl": "/api/public/appointments/by-token/tk_9f8e7d6c5b4a/ics"
}
```

*Errores:* `409 Conflict` (`SLOT_ALREADY_BOOKED` con `nearbySlots[]`), `402 Payment Required` (`DEPOSIT_REQUIRED_NO_SHOW`), `403 Forbidden` (`TENANT_SUSPENDED`).

---

### 2.2 Zona Autenticada (`/api/app/*`) — `OWNER` y `BARBER`

#### A. Organización, Sedes y Configuración (`identity` + `scheduling`)

| Método | Endpoint | Rol | HUs | Descripción | Códigos HTTP |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GET`/`POST`/`PATCH` | `/api/app/branches` | `OWNER` | HU-04, HU-17 | Listar, crear y personalizar sedes (logo, Maps, redes) | `200`, `201`, `402`, `422` |
| `GET`/`POST`/`PATCH` | `/api/app/services` | `OWNER` | HU-09, HU-16 | Gestión de servicios y recargo domicilio | `200`, `201`, `422` |
| `GET`/`POST`/`PATCH` | `/api/app/combos` | `OWNER` | HU-10 | Gestión de combos promocionales | `200`, `201`, `422` |
| `GET`/`POST`/`PATCH` | `/api/app/barbers` | `OWNER` | HU-11, HU-14, HU-16 | Registro de barberos, sedes asignadas, domicilio y buffers | `200`, `201`, `409`, `422` |
| `PUT` | `/api/app/barbers/{barberId}/commissions` | `OWNER` | HU-12 | Configura comisiones por servicio/modalidad | `200`, `422` |
| `GET`/`PUT` | `/api/app/barbers/{barberId}/schedules` | `OWNER`/`BARBER` | HU-13, HU-14 | Horarios partidos por sede sin cruce entre sedes | `200`, `409`, `422` |
| `GET`/`POST`/`DELETE` | `/api/app/barbers/{barberId}/time-blocks` | `OWNER`/`BARBER` | HU-15 | Bloqueos de almuerzo/descanso/vacaciones | `200`, `201`, `409`, `422` |
| `GET` | `/api/app/audit-logs` | `OWNER` | HU-08 | Consulta bitácora inmutable de acciones críticas | `200`, `403` |

#### B. Operación Diaria, Agenda, Clientes y Retención (`scheduling`)

| Método | Endpoint | Rol | HUs | Descripción | Códigos HTTP |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/app/branches/{branchId}/agenda?date=YYYY-MM-DD` | `OWNER` | HU-27 | Agenda diaria en columnas por barbero | `200`, `403` |
| `GET` | `/api/app/me/agenda?from=...&to=...` | `BARBER` | HU-28 | Agenda móvil del barbero (teléfonos enmascarados) | `200` |
| `POST` | `/api/app/branches/{branchId}/walk-ins` | `OWNER`/`BARBER` | HU-29 | Turno rápido walk-in en < 10 segundos | `201`, `409`, `422` |
| `PATCH` | `/api/app/appointments/{id}/status` | `OWNER`/`BARBER` | HU-30, HU-26 | Cambia estado (`IN_PROGRESS`, `COMPLETED`, `NO_SHOW`, `CANCELLED`) | `200`, `409`, `422` |
| `PATCH` | `/api/app/appointments/{id}/reassign` | `OWNER` | HU-31 | Mueve cita de hora y/o barbero | `200`, `409` |
| `POST` | `/api/app/branches/{branchId}/appointments/mass-reassign` | `OWNER` | HU-32 | Reasignación masiva por ausencia de barbero | `200`, `409` |
| `GET` | `/api/app/appointments/{id}/whatsapp-reminder` | `OWNER`/`BARBER` | HU-46 | Genera link `wa.me` prearmado (con política PII) | `200`, `403` |
| `GET` | `/api/app/clients/{clientId}/history` | `OWNER`/`BARBER` | HU-34 | Total visitas, barbero habitual, última visita (mask si `BARBER`) | `200`, `404` |
| `GET`/`POST` | `/api/app/clients/{clientId}/style-passports` | `OWNER`/`BARBER` | HU-33 | Notas técnicas y foto del corte | `200`, `201`, `413` |
| `GET` | `/api/app/clients/reactivation?days=30` | `OWNER` | HU-48 | Clientes > 30 días sin visitar con link WhatsApp | `200`, `403` |

#### C. Caja, Vales, Inventario, Liquidación y Suscripción (`finance` + `billing`)

| Método | Endpoint | Rol | HUs | Descripción | Códigos HTTP |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/app/appointments/{id}/checkout` | `OWNER`/`BARBER` | HU-36, HU-37 | Cobro mixto + propina + congelamiento comisión | `201`, `409`, `422` |
| `POST` | `/api/app/branches/{branchId}/product-sales` | `OWNER`/`BARBER` | HU-39 | Venta rápida independiente con descuento de stock | `201`, `409`, `422` |
| `GET`/`POST`/`PATCH` | `/api/app/branches/{branchId}/products` | `OWNER` | HU-40 | Inventario por sede y alertas de stock mínimo | `200`, `201`, `422` |
| `GET`/`POST` | `/api/app/branches/{branchId}/advances` | `OWNER` | HU-38 | Registro de vales/adelantos a barberos | `200`, `201`, `422` |
| `GET`/`POST` | `/api/app/branches/{branchId}/expenses` | `OWNER` | HU-41 | Gastos operativos de caja | `200`, `201`, `422` |
| `GET`/`POST` | `/api/app/branches/{branchId}/settlements` | `OWNER` | HU-42 | Cálculo y cierre de liquidación por rango de fechas | `200`, `201`, `422` |
| `GET` | `/api/app/me/earnings?from=...&to=...` | `BARBER` | HU-43 | Producción hoy/semana, propinas e historial de vales | `200` |
| `POST` | `/api/app/branches/{branchId}/cash-close` | `OWNER` | HU-44 | Cierre de caja diario (esperado vs contado) | `201`, `409`, `422` |
| `GET` | `/api/app/billing/subscription` | `OWNER` | HU-50, HU-51 | Estado del plan, días de prueba/gracia y facturas | `200` |
| `POST` | `/api/app/billing/checkout` | `OWNER` | HU-50 | Genera sesión de pago Wompi / MercadoPago | `201`, `422` |

**Payload Representativo `POST /api/app/appointments/{id}/checkout`:**

```json
{
  "tipAmount": 5000.00,
  "productItems": [{ "productId": "uuid-cera-1", "quantity": 1 }],
  "splits": [
    { "method": "CASH", "amount": 25000.00 },
    { "method": "NEQUI", "amount": 25000.00 }
  ]
}
```

---

### 2.3 Zona SuperAdmin (`/api/admin/*`) y Webhooks (`/api/webhooks/*`)

| Método | Endpoint | Rol | HUs | Descripción | Códigos HTTP |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/admin/dashboard` | `SUPERADMIN` | HU-52 | Total barberías, activas vs trial vs suspendidas, citas y MRR | `200`, `403` |
| `GET` | `/api/admin/tenants/adoption` | `SUPERADMIN` | HU-54 | Citas últimos 7 días por tenant y flag `churnRisk` | `200`, `403` |
| `PATCH` | `/api/admin/tenants/{orgId}/subscription` | `SUPERADMIN` | HU-53 | Activar, extender días de prueba o suspender manualmente | `200`, `404`, `422` |
| `POST` | `/api/webhooks/wompi` | Pasarela | HU-50 | Webhook idempotente firmado HMAC para pagos Wompi | `200`, `401` |
| `POST` | `/api/webhooks/mercadopago` | Pasarela | HU-50 | Webhook idempotente firmado para MercadoPago | `200`, `401` |

---

## 3. Plan de Ejecución y Backlog de Issues por Sprints (Equipo de 3)

División estricta para evitar conflictos de merge:

- **Dev 1 (Backend `identity` + `scheduling`):** Autenticación, Multi-tenancy, Catálogo, Disponibilidad, Concurrencia `btree_gist`, Agenda, Walk-in, Pasaporte de estilo y Notificaciones.
- **Dev 2 (Backend `finance` + `billing`):** Caja, Pagos mixtos, Propinas, Comisiones congeladas, Vales, Inventario, Gastos, Liquidaciones, Cierre de caja, Suscripciones, Webhooks y SuperAdmin.
- **Dev 3 (Frontend Next.js 15 + BFF):** `app/(public)/[slug]`, BFF cookies HttpOnly, Panel `/app/*`, Sala TV `/tv/[slug]`, Panel `/admin/*` y `openapi-typescript`.

| Sprint | Issue # | Rama | Responsable | Alcance (HUs) |
| :--- | :--- | :--- | :--- | :--- |
| **Sprint 0** | `ISS-01` | `chore/backend-scaffold` | Dev 1 | Scaffold Java 21 + Spring Boot 3.4 + Virtual Threads + Flyway `V1__init_schema.sql` + Testcontainers PG16 + Redis |
| **Sprint 0** | `ISS-02` | `chore/frontend-scaffold` | Dev 3 | Scaffold Next.js 15 + Tailwind + shadcn/ui + TanStack Query + BFF `/api/auth/*` + script `openapi-typescript` |
| **Sprint 1** | `ISS-03` | `feat/identity-auth-tenancy` | Dev 1 | Registro <2m, slug único, JWT, `TenantContext`, multi-sede, recuperación contraseña, `PhoneMaskingSerializer`, auditoría (`HU-01..HU-08`) |
| **Sprint 1** | `ISS-04` | `feat/billing-plans-trial` | Dev 2 | Planes, trial automático 14 días, `SubscriptionGuard`, webhooks Wompi/MP idempotentes (`HU-49, HU-50`) |
| **Sprint 1** | `ISS-05` | `feat/ui-auth-onboarding` | Dev 3 | Pantallas `/login`, `/register`, `/reset-password`, selector de sede y guard de roles (`HU-01, HU-02, HU-04, HU-05, HU-07`) |
| **Sprint 2** | `ISS-06` | `feat/scheduling-catalog` | Dev 1 | Servicios, combos, barberos, horarios partidos, barberos flotantes, bloqueos, domicilio+buffer, perfil público (`HU-09..HU-17`) |
| **Sprint 2** | `ISS-07` | `feat/scheduling-public-booking` | Dev 1 | Disponibilidad Redis, reserva sin login, `EXCLUDE USING gist`, `409` + `nearbySlots`, `.ics`, cancelación/reprogramación, No-Show (`HU-18..HU-26`) |
| **Sprint 2** | `ISS-08` | `feat/ui-public-booking` | Dev 3 | Página móvil `/[slug]`, flujo domicilio, comprobante + calendario, `/r/[token]` (`HU-17..HU-26`) |
| **Sprint 3** | `ISS-09` | `feat/scheduling-daily-ops` | Dev 1 | Agenda columnas, agenda barbero, walk-in, cambio estado, reasignación individual y masiva, pasaporte estilo, historial, sala TV (`HU-27..HU-35`) |
| **Sprint 3** | `ISS-10` | `feat/ui-agenda-ops` | Dev 3 | Vistas `/app/agenda`, `/app/mi-agenda`, walk-in modal <10s, pasaporte estilo y `/tv/[slug]` (`HU-27..HU-35`) |
| **Sprint 4** | `ISS-11` | `feat/finance-pos-inventory` | Dev 2 | Cobro mixto + propinas + congelamiento comisión, venta rápida, inventario + alertas, vales, gastos (`HU-12, HU-36..HU-41`) |
| **Sprint 4** | `ISS-12` | `feat/finance-settlements-close` | Dev 2 | Liquidación por rango, ganancias barbero, cierre de caja diario (`HU-42..HU-44`) |
| **Sprint 4** | `ISS-13` | `feat/ui-finance-pos` | Dev 3 | Vistas `/app/caja`, `/app/inventario`, `/app/liquidacion` (Dueño y Barbero) (`HU-36..HU-44`) |
| **Sprint 5** | `ISS-14` | `feat/notifications-retention` | Dev 1 | Correo confirmación/cancelación async, `wa.me` 1-clic, cron recordatorio 2h Pro, lista reactivación >30d (`HU-45..HU-48`) |
| **Sprint 5** | `ISS-15` | `feat/billing-mora-superadmin` | Dev 2 | Job bloqueo gradual mora (`PAST_DUE` -> `SUSPENDED`), dashboard MRR, gestión manual, adopción 7d (`HU-51..HU-54`) |
| **Sprint 5** | `ISS-16` | `feat/ui-retention-superadmin` | Dev 3 | Reactivación >30d, facturación `/app/configuracion`, panel `/admin` y `/admin/tenants` (`HU-46..HU-54`) |
