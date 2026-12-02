# Diseño de Base de Datos y Esquema PostgreSQL 16

**Versión:** 1.0.0  
**Motor:** PostgreSQL 16+ (UTC estricto con `TIMESTAMPTZ`, extensión `btree_gist`, migraciones con **Flyway**)  
**Documentos Relacionados:** [`srs.md`](../02-srs/srs.md) | [`arquitectura.md`](../03-arquitectura/arquitectura.md)

---

## 1. Principios de Diseño de Datos

1. **Aislamiento Multi-Tenant:** Toda tabla de negocio posee `organization_id UUID NOT NULL` con clave foránea a `organizations(id)` e índices compuestos iniciando por `organization_id`.
2. **UTC Estricto (`TIMESTAMPTZ`):** Todas las marcas de tiempo se almacenan en UTC (`TIMESTAMPTZ`). La UI y los cálculos de jornada diaria convierten usando `branches.timezone` (identificador IANA).
3. **Anti-Solapamiento Atómico (`btree_gist`):** La tabla `appointments` almacena `occupied_range TSTZRANGE` (que ya incluye `travel_buffer_before_min` y `travel_buffer_after_min` en domicilios) y aplica `EXCLUDE USING gist (barber_id WITH =, occupied_range WITH &&) WHERE (status IN ('PENDING', 'CONFIRMED', 'IN_PROGRESS'))`. Esto protege incluso a barberos flotantes entre sedes (`HU-14`, `HU-22`).
4. **Inmutabilidad Financiera:** Los cobros (`payments`, `payment_splits`), vales (`barber_advances`), auditoría (`audit_logs`) y snapshots (`price_charged`, `commission_rate_applied`, `barber_commission_amount`) nunca se actualizan ni eliminan tras su emisión (`HU-08`, `HU-36`, `HU-37`, `HU-38`).

---

## 2. Diagrama Entidad-Relación (Mermaid)

```mermaid
erDiagram
    organizations ||--o{ branches : "tiene"
    organizations ||--o{ users : "pertenece"
    organizations ||--o{ services : "ofrece"
    organizations ||--o{ service_combos : "agrupa"
    organizations ||--o{ clients : "atiende"
    organizations ||--|| subscriptions : "contrata"

    users ||--o| barbers : "es"
    barbers ||--o{ barber_branches : "trabaja_en"
    branches ||--o{ barber_branches : "asigna"

    barbers ||--o{ barber_work_schedules : "tiene_horario"
    barbers ||--o{ barber_time_blocks : "bloquea"
    barbers ||--o{ barber_commission_rules : "regla_comision"

    branches ||--o{ appointments : "recibe"
    barbers ||--o{ appointments : "atiende"
    clients ||--o{ appointments : "agenda"
    appointments ||--o{ appointment_items : "contiene"
    appointments ||--o| payments : "se_cobra_en"

    clients ||--o{ style_passports : "registra_estilo"
    appointments ||--o{ style_passports : "origina"

    payments ||--o{ payment_splits : "divide_en"
    payments ||--o{ product_sales : "incluye_venta"
    branches ||--o{ products : "almacena"
    products ||--o{ product_sales : "se_vende"

    barbers ||--o{ barber_advances : "solicita_vales"
    barbers ||--o{ barber_settlements : "liquida"
    branches ||--o{ expenses : "registra_gasto"
    branches ||--o{ cash_register_closes : "cierra_caja"

    plans ||--o{ subscriptions : "define"
    subscriptions ||--o{ subscription_invoices : "genera"
```

---

## 3. Diccionario de Datos por Bounded Context

### 3.1 Bounded Context: `identity`

#### `organizations` (HU-01, HU-02, HU-03, HU-25, HU-26)

| Columna | Tipo | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Identificador único del tenant. |
| `name` | `VARCHAR(120)` | `NOT NULL` | Nombre comercial de la barbería. |
| `slug` | `VARCHAR(80)` | `NOT NULL, UNIQUE` | URL pública única (`/[slug]`). |
| `owner_email` | `VARCHAR(180)` | `NOT NULL` | Correo principal de contacto del dueño. |
| `phone` | `VARCHAR(30)` | `NOT NULL` | Teléfono principal en formato E.164. |
| `country_code` | `CHAR(2)` | `NOT NULL DEFAULT 'CO'` | País ISO-3166-1 alfa-2. |
| `currency_code` | `CHAR(3)` | `NOT NULL DEFAULT 'COP'` | Moneda ISO-4217. |
| `default_timezone` | `VARCHAR(64)` | `NOT NULL DEFAULT 'America/Bogota'` | Zona horaria IANA por defecto. |
| `max_no_shows_allowed` | `SMALLINT` | `NOT NULL DEFAULT 2` | Límite de inasistencias antes de exigir abono. |
| `min_cancellation_hours` | `SMALLINT` | `NOT NULL DEFAULT 2` | Horas mínimas de anticipación para cancelar/reprogramar. |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | Auditoría temporal UTC. |

#### `branches` (HU-04, HU-17, HU-19)

| Columna | Tipo | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Identificador único de la sede. |
| `organization_id` | `UUID` | `FK -> organizations(id)` | Tenant propietario. |
| `name` | `VARCHAR(120)` | `NOT NULL` | Nombre de la sucursal. |
| `slug` | `VARCHAR(80)` | `NOT NULL` | Slug interno de sede (`UNIQUE (organization_id, slug)`). |
| `address` | `VARCHAR(255)` | `NULL` | Dirección física de la sede. |
| `google_maps_url` | `TEXT` | `NULL` | Enlace directo a Google Maps. |
| `phone` | `VARCHAR(30)` | `NULL` | WhatsApp/teléfono de la sede. |
| `logo_url` | `TEXT` | `NULL` | URL del logo en Object Storage. |
| `social_links` | `JSONB` | `NOT NULL DEFAULT '{}'` | Redes sociales (`instagram`, `tiktok`, `facebook`). |
| `timezone` | `VARCHAR(64)` | `NOT NULL` | Zona horaria IANA de la sede. |
| `is_active` | `BOOLEAN` | `NOT NULL DEFAULT TRUE` | Estado operativo de la sede. |

#### `users` & `password_reset_tokens` (HU-01, HU-05, HU-07)

- `users`: `id (PK)`, `organization_id (FK NULLABLE solo para SUPERADMIN)`, `email (UNIQUE)`, `password_hash`, `full_name`, `role ('SUPERADMIN'|'OWNER'|'BARBER')`, `is_active`, `created_at`, `updated_at`.
- `password_reset_tokens`: `id (PK)`, `user_id (FK -> users)`, `token_hash (UNIQUE)`, `expires_at`, `used_at`, `created_at`.

#### `barbers` & `barber_branches` (HU-11, HU-14, HU-16)

- `barbers`: `id (PK)`, `organization_id (FK)`, `user_id (FK UNIQUE -> users)`, `display_name`, `avatar_url`, `default_commission_rate NUMERIC(5,2)`, `home_service_enabled BOOLEAN`, `travel_buffer_before_min SMALLINT`, `travel_buffer_after_min SMALLINT`, `is_active`.
- `barber_branches`: `barber_id (FK)`, `branch_id (FK)`, `organization_id (FK)`, `is_primary BOOLEAN`, `PK (barber_id, branch_id)`.

#### `audit_logs` (HU-08, HU-53)

- Tabla append-only: `id (PK)`, `organization_id (FK NULLABLE para acciones globales)`, `actor_user_id (FK)`, `entity_type`, `entity_id`, `action`, `previous_state JSONB`, `new_state JSONB`, `ip_address VARCHAR(45)`, `created_at`. Índice `(organization_id, created_at DESC)`.

---

### 3.2 Bounded Context: `scheduling`

#### `services`, `service_combos` & `service_combo_items` (HU-09, HU-10, HU-16, HU-23)

- `services`: `id (PK)`, `organization_id (FK)`, `name`, `description`, `price NUMERIC(12,2)`, `duration_minutes SMALLINT`, `home_service_allowed BOOLEAN`, `home_service_surcharge NUMERIC(12,2)`, `is_active`.
- `service_combos`: `id (PK)`, `organization_id (FK)`, `name`, `description`, `combo_price NUMERIC(12,2)`, `total_duration_minutes SMALLINT`, `is_active`.
- `service_combo_items`: `combo_id (FK)`, `service_id (FK)`, `organization_id (FK)`, `PK (combo_id, service_id)`.

#### `barber_work_schedules` & `barber_time_blocks` (HU-13, HU-14, HU-15)

- `barber_work_schedules`: `id (PK)`, `organization_id (FK)`, `barber_id (FK)`, `branch_id (FK)`, `day_of_week SMALLINT (1..7)`, `start_time TIME`, `end_time TIME`, `allows_home_service BOOLEAN`. Soporta turnos partidos (múltiples filas por día).
- `barber_time_blocks`: `id (PK)`, `organization_id (FK)`, `barber_id (FK)`, `branch_id (FK NULLABLE)`, `block_type ('LUNCH'|'PERSONAL'|'VACATION')`, `reason`, `start_at TIMESTAMPTZ`, `end_at TIMESTAMPTZ`, `created_by (FK -> users)`.

#### `clients` & `style_passports` (HU-18, HU-26, HU-33, HU-34, HU-48)

- `clients`: `id (PK)`, `organization_id (FK)`, `full_name`, `phone`, `email`, `no_show_count INT DEFAULT 0`, `requires_deposit BOOLEAN DEFAULT FALSE`, `last_visit_at TIMESTAMPTZ`, `UNIQUE (organization_id, phone)`.
- `style_passports`: `id (PK)`, `organization_id (FK)`, `client_id (FK)`, `barber_id (FK)`, `appointment_id (FK NULLABLE)`, `technical_notes TEXT`, `photo_url TEXT`, `created_at`.

#### `appointments` & `appointment_items` (HU-18..HU-32, HU-35, HU-36, HU-45..HU-47)

- `appointments`: `id (PK)`, `organization_id (FK)`, `branch_id (FK)`, `barber_id (FK)`, `client_id (FK)`, `status`, `modality ('IN_SHOP'|'HOME_SERVICE')`, `is_walk_in BOOLEAN`, `start_at TIMESTAMPTZ`, `end_at TIMESTAMPTZ`, `occupied_range TSTZRANGE NOT NULL`, `home_address`, `home_address_notes`, `home_surcharge_charged NUMERIC(12,2)`, `total_amount NUMERIC(12,2)`, `cancel_token VARCHAR(64) UNIQUE`, `reminder_sent_at TIMESTAMPTZ`, `notes`.
  - **Restricción crítica:** `CONSTRAINT no_overlapping_appointments EXCLUDE USING gist (barber_id WITH =, occupied_range WITH &&) WHERE (status IN ('PENDING', 'CONFIRMED', 'IN_PROGRESS'))`.
  - **Índices compuestos:** `(organization_id, branch_id, start_at)`, `(barber_id, start_at)` para agenda móvil/columnas y `(status, start_at) WHERE reminder_sent_at IS NULL` para cron Pro.
- `appointment_items` (Inmutabilidad financiera): `id (PK)`, `organization_id (FK)`, `appointment_id (FK)`, `item_type ('SERVICE'|'COMBO')`, `service_id (FK NULLABLE)`, `combo_id (FK NULLABLE)`, `item_name_snapshot`, `duration_minutes_snapshot`, **`price_charged NUMERIC(12,2)`**, **`commission_rate_applied NUMERIC(5,2)`**, **`barber_commission_amount NUMERIC(12,2)`**.

---

### 3.3 Bounded Context: `finance`

- `barber_commission_rules` (HU-12): `id (PK)`, `organization_id (FK)`, `barber_id (FK)`, `service_id (FK NULLABLE)`, `modality ('IN_SHOP'|'HOME_SERVICE'|'PRODUCT')`, `commission_rate NUMERIC(5,2)`.
- `products` (HU-39, HU-40): `id (PK)`, `organization_id (FK)`, `branch_id (FK)`, `name`, `sku`, `sale_price NUMERIC(12,2)`, `unit_cost NUMERIC(12,2)`, `stock_quantity INT CHECK >= 0`, `min_stock_alert INT`, `is_active`.
- `payments` (HU-36, HU-37): `id (PK)`, `organization_id (FK)`, `branch_id (FK)`, `appointment_id (FK UNIQUE NULLABLE)`, `barber_id (FK NULLABLE)`, `client_id (FK NULLABLE)`, `subtotal_services NUMERIC(12,2)`, `subtotal_products NUMERIC(12,2)`, `tip_amount NUMERIC(12,2)`, `total_paid NUMERIC(12,2)`, `collected_by_user_id (FK)`, `settlement_id (FK NULLABLE)`, `paid_at TIMESTAMPTZ`.
- `payment_splits` (HU-37): `id (PK)`, `organization_id (FK)`, `payment_id (FK)`, `method ('CASH'|'CARD'|'NEQUI'|'TRANSFER')`, `amount NUMERIC(12,2) CHECK > 0`.
- `product_sales` (HU-39): `id (PK)`, `organization_id (FK)`, `branch_id (FK)`, `payment_id (FK)`, `product_id (FK)`, `barber_id (FK NULLABLE)`, `quantity INT CHECK > 0`, **`unit_price_charged NUMERIC(12,2)`**, **`unit_cost_snapshot NUMERIC(12,2)`**, **`commission_rate_applied NUMERIC(5,2)`**, **`barber_commission_amount NUMERIC(12,2)`**.
- `barber_advances` (HU-38): `id (PK)`, `organization_id (FK)`, `branch_id (FK)`, `barber_id (FK)`, `amount NUMERIC(12,2) CHECK > 0`, `reason`, `issued_by_user_id (FK)`, `issued_at TIMESTAMPTZ`, `settlement_id (FK NULLABLE)`.
- `expenses` (HU-41): `id (PK)`, `organization_id (FK)`, `branch_id (FK)`, `category`, `description`, `amount NUMERIC(12,2) CHECK > 0`, `payment_method`, `expense_date DATE`, `recorded_by_user_id (FK)`.
- `barber_settlements` (HU-42): `id (PK)`, `organization_id (FK)`, `branch_id (FK)`, `barber_id (FK)`, `period_start DATE`, `period_end DATE`, `total_produced`, `total_commissions`, `total_tips`, `total_advances`, `net_payout`, `settled_by_user_id (FK)`, `settled_at`.
- `cash_register_closes` (HU-44): `id (PK)`, `organization_id (FK)`, `branch_id (FK)`, `close_date DATE`, `expected_cash`, `counted_cash`, `expected_card`, `expected_transfer`, `difference_amount`, `notes`, `closed_by_user_id (FK)`, `closed_at`, `UNIQUE (branch_id, close_date)`.

---

### 3.4 Bounded Context: `billing`

- `plans` (HU-47, HU-50): `id (PK)`, `code ('BASIC'|'PRO'|'MULTI_BRANCH') UNIQUE`, `name`, `max_branches INT`, `monthly_price NUMERIC(12,2)`, `quarterly_price NUMERIC(12,2)`, `annual_price NUMERIC(12,2)`, `auto_whatsapp_reminders BOOLEAN`, `is_active`.
- `subscriptions` (HU-49..HU-53): `id (PK)`, `organization_id (FK UNIQUE)`, `plan_id (FK)`, `billing_cycle ('TRIAL'|'MONTHLY'|'QUARTERLY'|'ANNUAL')`, `status ('TRIAL'|'ACTIVE'|'PAST_DUE'|'SUSPENDED')`, `trial_ends_at TIMESTAMPTZ`, `current_period_start TIMESTAMPTZ`, `current_period_end TIMESTAMPTZ`, `grace_ends_at TIMESTAMPTZ`, `manual_override_notes TEXT`, `updated_at TIMESTAMPTZ`.
- `subscription_invoices` (HU-50, HU-52): `id (PK)`, `organization_id (FK)`, `subscription_id (FK)`, `plan_id (FK)`, `amount NUMERIC(12,2)`, `currency_code CHAR(3)`, `gateway ('WOMPI'|'MERCADOPAGO'|'MANUAL')`, `external_reference VARCHAR(120) UNIQUE`, `status ('PENDING'|'PAID'|'FAILED')`, `paid_at TIMESTAMPTZ`, `created_at`.
- `payment_webhook_events` (HU-50, RNF-05): `id (PK)`, `gateway VARCHAR(30)`, `provider_event_id VARCHAR(120)`, `event_type VARCHAR(80)`, `payload JSONB`, `processed_at TIMESTAMPTZ`, `UNIQUE (gateway, provider_event_id)`.

---

## 4. Script SQL Completo para Flyway (`V1__init_schema.sql`)

```sql
-- ============================================================================
-- Flyway Migration: V1__init_schema.sql
-- Motor: PostgreSQL 16+ (UTC estricto)
-- Descripción: Esquema inicial Multi-Tenant SaaS Barberías (HU-01 a HU-54)
-- ============================================================================

CREATE EXTENSION IF NOT EXISTS "pgcrypto";
CREATE EXTENSION IF NOT EXISTS "btree_gist";

-- ============================================================================
-- 1. IDENTITY CONTEXT
-- ============================================================================

CREATE TABLE organizations (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name                    VARCHAR(120) NOT NULL,
    slug                    VARCHAR(80)  NOT NULL UNIQUE,
    owner_email             VARCHAR(180) NOT NULL,
    phone                   VARCHAR(30)  NOT NULL,
    country_code            CHAR(2)      NOT NULL DEFAULT 'CO',
    currency_code           CHAR(3)      NOT NULL DEFAULT 'COP',
    default_timezone        VARCHAR(64)  NOT NULL DEFAULT 'America/Bogota',
    max_no_shows_allowed    SMALLINT     NOT NULL DEFAULT 2 CHECK (max_no_shows_allowed >= 1),
    min_cancellation_hours  SMALLINT     NOT NULL DEFAULT 2 CHECK (min_cancellation_hours >= 0),
    created_at              TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE branches (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID         NOT NULL REFERENCES organizations(id),
    name            VARCHAR(120) NOT NULL,
    slug            VARCHAR(80)  NOT NULL,
    address         VARCHAR(255),
    google_maps_url TEXT,
    phone           VARCHAR(30),
    logo_url        TEXT,
    social_links    JSONB        NOT NULL DEFAULT '{}'::jsonb,
    timezone        VARCHAR(64)  NOT NULL DEFAULT 'America/Bogota',
    is_active       BOOLEAN      NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    UNIQUE (organization_id, slug)
);

CREATE INDEX idx_branches_org_active ON branches (organization_id, is_active);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID         REFERENCES organizations(id),
    email           VARCHAR(180) NOT NULL UNIQUE,
    password_hash   VARCHAR(255) NOT NULL,
    full_name       VARCHAR(120) NOT NULL,
    role            VARCHAR(20)  NOT NULL CHECK (role IN ('SUPERADMIN', 'OWNER', 'BARBER')),
    is_active       BOOLEAN      NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    CONSTRAINT chk_user_org_by_role CHECK (
        (role = 'SUPERADMIN' AND organization_id IS NULL) OR
        (role IN ('OWNER', 'BARBER') AND organization_id IS NOT NULL)
    )
);

CREATE INDEX idx_users_org_role ON users (organization_id, role);

CREATE TABLE password_reset_tokens (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     UUID         NOT NULL REFERENCES users(id),
    token_hash  VARCHAR(128) NOT NULL UNIQUE,
    expires_at  TIMESTAMPTZ  NOT NULL,
    used_at     TIMESTAMPTZ,
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE barbers (
    id                        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id           UUID          NOT NULL REFERENCES organizations(id),
    user_id                   UUID          NOT NULL UNIQUE REFERENCES users(id),
    display_name              VARCHAR(120)  NOT NULL,
    avatar_url                TEXT,
    default_commission_rate   NUMERIC(5,2)  NOT NULL DEFAULT 50.00 CHECK (default_commission_rate BETWEEN 0 AND 100),
    home_service_enabled      BOOLEAN       NOT NULL DEFAULT FALSE,
    travel_buffer_before_min  SMALLINT      NOT NULL DEFAULT 20 CHECK (travel_buffer_before_min >= 0),
    travel_buffer_after_min   SMALLINT      NOT NULL DEFAULT 20 CHECK (travel_buffer_after_min >= 0),
    is_active                 BOOLEAN       NOT NULL DEFAULT TRUE,
    created_at                TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    updated_at                TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_barbers_org_active ON barbers (organization_id, is_active);

CREATE TABLE barber_branches (
    barber_id       UUID    NOT NULL REFERENCES barbers(id),
    branch_id       UUID    NOT NULL REFERENCES branches(id),
    organization_id UUID    NOT NULL REFERENCES organizations(id),
    is_primary      BOOLEAN NOT NULL DEFAULT FALSE,
    PRIMARY KEY (barber_id, branch_id)
);

CREATE INDEX idx_barber_branches_org_branch ON barber_branches (organization_id, branch_id);

CREATE TABLE audit_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID        REFERENCES organizations(id),
    actor_user_id   UUID        REFERENCES users(id),
    entity_type     VARCHAR(60) NOT NULL,
    entity_id       UUID        NOT NULL,
    action          VARCHAR(60) NOT NULL,
    previous_state  JSONB,
    new_state       JSONB,
    ip_address      VARCHAR(45),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_audit_logs_org_created ON audit_logs (organization_id, created_at DESC);

-- ============================================================================
-- 2. SCHEDULING CONTEXT
-- ============================================================================

CREATE TABLE services (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id         UUID           NOT NULL REFERENCES organizations(id),
    name                    VARCHAR(120)   NOT NULL,
    description             TEXT,
    price                   NUMERIC(12,2)  NOT NULL CHECK (price >= 0),
    duration_minutes        SMALLINT       NOT NULL CHECK (duration_minutes > 0),
    home_service_allowed    BOOLEAN        NOT NULL DEFAULT FALSE,
    home_service_surcharge  NUMERIC(12,2)  NOT NULL DEFAULT 0 CHECK (home_service_surcharge >= 0),
    is_active               BOOLEAN        NOT NULL DEFAULT TRUE,
    created_at              TIMESTAMPTZ    NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ    NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_services_org_active ON services (organization_id, is_active);

CREATE TABLE service_combos (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id         UUID           NOT NULL REFERENCES organizations(id),
    name                    VARCHAR(120)   NOT NULL,
    description             TEXT,
    combo_price             NUMERIC(12,2)  NOT NULL CHECK (combo_price >= 0),
    total_duration_minutes  SMALLINT       NOT NULL CHECK (total_duration_minutes > 0),
    is_active               BOOLEAN        NOT NULL DEFAULT TRUE,
    created_at              TIMESTAMPTZ    NOT NULL DEFAULT NOW()
);

CREATE TABLE service_combo_items (
    combo_id        UUID NOT NULL REFERENCES service_combos(id),
    service_id      UUID NOT NULL REFERENCES services(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    PRIMARY KEY (combo_id, service_id)
);

CREATE TABLE barber_work_schedules (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID     NOT NULL REFERENCES organizations(id),
    barber_id           UUID     NOT NULL REFERENCES barbers(id),
    branch_id           UUID     NOT NULL REFERENCES branches(id),
    day_of_week         SMALLINT NOT NULL CHECK (day_of_week BETWEEN 1 AND 7),
    start_time          TIME     NOT NULL,
    end_time            TIME     NOT NULL,
    allows_home_service BOOLEAN  NOT NULL DEFAULT FALSE,
    CHECK (start_time < end_time)
);

CREATE INDEX idx_schedules_barber_day ON barber_work_schedules (organization_id, barber_id, day_of_week);

CREATE TABLE barber_time_blocks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID        NOT NULL REFERENCES organizations(id),
    barber_id       UUID        NOT NULL REFERENCES barbers(id),
    branch_id       UUID        REFERENCES branches(id),
    block_type      VARCHAR(20) NOT NULL CHECK (block_type IN ('LUNCH', 'PERSONAL', 'VACATION')),
    reason          VARCHAR(200),
    start_at        TIMESTAMPTZ NOT NULL,
    end_at          TIMESTAMPTZ NOT NULL,
    created_by      UUID        NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CHECK (start_at < end_at)
);

CREATE INDEX idx_time_blocks_barber_range ON barber_time_blocks (barber_id, start_at, end_at);

CREATE TABLE clients (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id  UUID         NOT NULL REFERENCES organizations(id),
    full_name        VARCHAR(120) NOT NULL,
    phone            VARCHAR(30)  NOT NULL,
    email            VARCHAR(180),
    no_show_count    INTEGER      NOT NULL DEFAULT 0 CHECK (no_show_count >= 0),
    requires_deposit BOOLEAN      NOT NULL DEFAULT FALSE,
    last_visit_at    TIMESTAMPTZ,
    created_at       TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at       TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    UNIQUE (organization_id, phone)
);

CREATE INDEX idx_clients_org_last_visit ON clients (organization_id, last_visit_at);

CREATE TABLE appointments (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id         UUID           NOT NULL REFERENCES organizations(id),
    branch_id               UUID           NOT NULL REFERENCES branches(id),
    barber_id               UUID           NOT NULL REFERENCES barbers(id),
    client_id               UUID           NOT NULL REFERENCES clients(id),
    status                  VARCHAR(20)    NOT NULL CHECK (status IN ('PENDING', 'CONFIRMED', 'IN_PROGRESS', 'COMPLETED', 'NO_SHOW', 'CANCELLED')),
    modality                VARCHAR(20)    NOT NULL DEFAULT 'IN_SHOP' CHECK (modality IN ('IN_SHOP', 'HOME_SERVICE')),
    is_walk_in              BOOLEAN        NOT NULL DEFAULT FALSE,
    start_at                TIMESTAMPTZ    NOT NULL,
    end_at                  TIMESTAMPTZ    NOT NULL,
    occupied_range          TSTZRANGE      NOT NULL,
    home_address            VARCHAR(255),
    home_address_notes      TEXT,
    home_surcharge_charged  NUMERIC(12,2)  NOT NULL DEFAULT 0 CHECK (home_surcharge_charged >= 0),
    total_amount            NUMERIC(12,2)  NOT NULL CHECK (total_amount >= 0),
    cancel_token            VARCHAR(64)    NOT NULL UNIQUE,
    reminder_sent_at        TIMESTAMPTZ,
    notes                   TEXT,
    created_at              TIMESTAMPTZ    NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ    NOT NULL DEFAULT NOW(),
    CHECK (start_at < end_at),
    CONSTRAINT no_overlapping_appointments EXCLUDE USING gist (
        barber_id WITH =,
        occupied_range WITH &&
    ) WHERE (status IN ('PENDING', 'CONFIRMED', 'IN_PROGRESS'))
);

CREATE INDEX idx_appointments_org_branch_start ON appointments (organization_id, branch_id, start_at);
CREATE INDEX idx_appointments_barber_start ON appointments (barber_id, start_at);
CREATE INDEX idx_appointments_pro_reminders ON appointments (status, start_at) WHERE reminder_sent_at IS NULL;

CREATE TABLE appointment_items (
    id                        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id           UUID           NOT NULL REFERENCES organizations(id),
    appointment_id            UUID           NOT NULL REFERENCES appointments(id),
    item_type                 VARCHAR(10)    NOT NULL CHECK (item_type IN ('SERVICE', 'COMBO')),
    service_id                UUID           REFERENCES services(id),
    combo_id                  UUID           REFERENCES service_combos(id),
    item_name_snapshot        VARCHAR(120)   NOT NULL,
    duration_minutes_snapshot SMALLINT       NOT NULL CHECK (duration_minutes_snapshot > 0),
    price_charged             NUMERIC(12,2)  NOT NULL CHECK (price_charged >= 0),
    commission_rate_applied   NUMERIC(5,2)   NOT NULL CHECK (commission_rate_applied BETWEEN 0 AND 100),
    barber_commission_amount  NUMERIC(12,2)  NOT NULL CHECK (barber_commission_amount >= 0),
    created_at                TIMESTAMPTZ    NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_appointment_items_appt ON appointment_items (appointment_id);

CREATE TABLE style_passports (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID        NOT NULL REFERENCES organizations(id),
    client_id       UUID        NOT NULL REFERENCES clients(id),
    barber_id       UUID        NOT NULL REFERENCES barbers(id),
    appointment_id  UUID        REFERENCES appointments(id),
    technical_notes TEXT        NOT NULL,
    photo_url       TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_style_passports_org_client ON style_passports (organization_id, client_id, created_at DESC);

-- ============================================================================
-- 3. FINANCE CONTEXT
-- ============================================================================

CREATE TABLE barber_commission_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID         NOT NULL REFERENCES organizations(id),
    barber_id       UUID         NOT NULL REFERENCES barbers(id),
    service_id      UUID         REFERENCES services(id),
    modality        VARCHAR(20)  NOT NULL CHECK (modality IN ('IN_SHOP', 'HOME_SERVICE', 'PRODUCT')),
    commission_rate NUMERIC(5,2) NOT NULL CHECK (commission_rate BETWEEN 0 AND 100),
    created_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE UNIQUE INDEX uq_commission_rule_tuple
    ON barber_commission_rules (barber_id, modality, COALESCE(service_id, '00000000-0000-0000-0000-000000000000'::uuid));

CREATE TABLE products (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID          NOT NULL REFERENCES organizations(id),
    branch_id       UUID          NOT NULL REFERENCES branches(id),
    name            VARCHAR(120)  NOT NULL,
    sku             VARCHAR(60),
    sale_price      NUMERIC(12,2) NOT NULL CHECK (sale_price >= 0),
    unit_cost       NUMERIC(12,2) NOT NULL CHECK (unit_cost >= 0),
    stock_quantity  INTEGER       NOT NULL DEFAULT 0 CHECK (stock_quantity >= 0),
    min_stock_alert INTEGER       NOT NULL DEFAULT 5 CHECK (min_stock_alert >= 0),
    is_active       BOOLEAN       NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_products_org_branch ON products (organization_id, branch_id, is_active);

CREATE TABLE barber_settlements (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id   UUID          NOT NULL REFERENCES organizations(id),
    branch_id         UUID          NOT NULL REFERENCES branches(id),
    barber_id         UUID          NOT NULL REFERENCES barbers(id),
    period_start      DATE          NOT NULL,
    period_end        DATE          NOT NULL,
    total_produced    NUMERIC(12,2) NOT NULL,
    total_commissions NUMERIC(12,2) NOT NULL,
    total_tips        NUMERIC(12,2) NOT NULL,
    total_advances    NUMERIC(12,2) NOT NULL,
    net_payout        NUMERIC(12,2) NOT NULL,
    settled_by_user_id UUID         NOT NULL REFERENCES users(id),
    settled_at        TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    CHECK (period_start <= period_end)
);

CREATE TABLE payments (
    id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id      UUID          NOT NULL REFERENCES organizations(id),
    branch_id            UUID          NOT NULL REFERENCES branches(id),
    appointment_id       UUID          UNIQUE REFERENCES appointments(id),
    barber_id            UUID          REFERENCES barbers(id),
    client_id            UUID          REFERENCES clients(id),
    subtotal_services    NUMERIC(12,2) NOT NULL DEFAULT 0 CHECK (subtotal_services >= 0),
    subtotal_products    NUMERIC(12,2) NOT NULL DEFAULT 0 CHECK (subtotal_products >= 0),
    tip_amount           NUMERIC(12,2) NOT NULL DEFAULT 0 CHECK (tip_amount >= 0),
    total_paid           NUMERIC(12,2) NOT NULL CHECK (total_paid >= 0),
    collected_by_user_id UUID          NOT NULL REFERENCES users(id),
    settlement_id        UUID          REFERENCES barber_settlements(id),
    paid_at              TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    created_at           TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_payments_org_branch_paid ON payments (organization_id, branch_id, paid_at);
CREATE INDEX idx_payments_barber_paid ON payments (barber_id, paid_at);

CREATE TABLE payment_splits (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID          NOT NULL REFERENCES organizations(id),
    payment_id      UUID          NOT NULL REFERENCES payments(id),
    method          VARCHAR(20)   NOT NULL CHECK (method IN ('CASH', 'CARD', 'NEQUI', 'TRANSFER')),
    amount          NUMERIC(12,2) NOT NULL CHECK (amount > 0)
);

CREATE INDEX idx_payment_splits_payment ON payment_splits (payment_id);

CREATE TABLE product_sales (
    id                       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id          UUID          NOT NULL REFERENCES organizations(id),
    branch_id                UUID          NOT NULL REFERENCES branches(id),
    payment_id               UUID          NOT NULL REFERENCES payments(id),
    product_id               UUID          NOT NULL REFERENCES products(id),
    barber_id                UUID          REFERENCES barbers(id),
    quantity                 INTEGER       NOT NULL CHECK (quantity > 0),
    unit_price_charged       NUMERIC(12,2) NOT NULL CHECK (unit_price_charged >= 0),
    unit_cost_snapshot       NUMERIC(12,2) NOT NULL CHECK (unit_cost_snapshot >= 0),
    commission_rate_applied  NUMERIC(5,2)  NOT NULL DEFAULT 0 CHECK (commission_rate_applied BETWEEN 0 AND 100),
    barber_commission_amount NUMERIC(12,2) NOT NULL DEFAULT 0 CHECK (barber_commission_amount >= 0),
    created_at               TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);

CREATE TABLE barber_advances (
    id                 UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id    UUID          NOT NULL REFERENCES organizations(id),
    branch_id          UUID          NOT NULL REFERENCES branches(id),
    barber_id          UUID          NOT NULL REFERENCES barbers(id),
    amount             NUMERIC(12,2) NOT NULL CHECK (amount > 0),
    reason             VARCHAR(255)  NOT NULL,
    issued_by_user_id  UUID          NOT NULL REFERENCES users(id),
    settlement_id      UUID          REFERENCES barber_settlements(id),
    issued_at          TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_advances_org_barber ON barber_advances (organization_id, barber_id, issued_at);

CREATE TABLE expenses (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID          NOT NULL REFERENCES organizations(id),
    branch_id           UUID          NOT NULL REFERENCES branches(id),
    category            VARCHAR(60)   NOT NULL,
    description         VARCHAR(255)  NOT NULL,
    amount              NUMERIC(12,2) NOT NULL CHECK (amount > 0),
    payment_method      VARCHAR(20)   NOT NULL CHECK (payment_method IN ('CASH', 'CARD', 'NEQUI', 'TRANSFER')),
    expense_date        DATE          NOT NULL,
    recorded_by_user_id UUID          NOT NULL REFERENCES users(id),
    created_at          TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_expenses_org_branch_date ON expenses (organization_id, branch_id, expense_date);

CREATE TABLE cash_register_closes (
    id                 UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id    UUID          NOT NULL REFERENCES organizations(id),
    branch_id          UUID          NOT NULL REFERENCES branches(id),
    close_date         DATE          NOT NULL,
    expected_cash      NUMERIC(12,2) NOT NULL,
    counted_cash       NUMERIC(12,2) NOT NULL,
    expected_card      NUMERIC(12,2) NOT NULL,
    expected_transfer  NUMERIC(12,2) NOT NULL,
    difference_amount  NUMERIC(12,2) NOT NULL,
    notes              TEXT,
    closed_by_user_id  UUID          NOT NULL REFERENCES users(id),
    closed_at          TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    UNIQUE (branch_id, close_date)
);

-- ============================================================================
-- 4. BILLING & SUPERADMIN CONTEXT
-- ============================================================================

CREATE TABLE plans (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code                    VARCHAR(30)   NOT NULL UNIQUE CHECK (code IN ('BASIC', 'PRO', 'MULTI_BRANCH')),
    name                    VARCHAR(80)   NOT NULL,
    max_branches            INTEGER       NOT NULL CHECK (max_branches >= 1),
    monthly_price           NUMERIC(12,2) NOT NULL CHECK (monthly_price >= 0),
    quarterly_price         NUMERIC(12,2) NOT NULL CHECK (quarterly_price >= 0),
    annual_price            NUMERIC(12,2) NOT NULL CHECK (annual_price >= 0),
    auto_whatsapp_reminders BOOLEAN       NOT NULL DEFAULT FALSE,
    is_active               BOOLEAN       NOT NULL DEFAULT TRUE
);

CREATE TABLE subscriptions (
    id                    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id       UUID        NOT NULL UNIQUE REFERENCES organizations(id),
    plan_id               UUID        NOT NULL REFERENCES plans(id),
    billing_cycle         VARCHAR(20) NOT NULL CHECK (billing_cycle IN ('TRIAL', 'MONTHLY', 'QUARTERLY', 'ANNUAL')),
    status                VARCHAR(20) NOT NULL CHECK (status IN ('TRIAL', 'ACTIVE', 'PAST_DUE', 'SUSPENDED')),
    trial_ends_at         TIMESTAMPTZ NOT NULL,
    current_period_start  TIMESTAMPTZ NOT NULL,
    current_period_end    TIMESTAMPTZ NOT NULL,
    grace_ends_at         TIMESTAMPTZ,
    manual_override_notes TEXT,
    updated_at            TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_subscriptions_status_end ON subscriptions (status, current_period_end);

CREATE TABLE subscription_invoices (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID          NOT NULL REFERENCES organizations(id),
    subscription_id     UUID          NOT NULL REFERENCES subscriptions(id),
    plan_id             UUID          NOT NULL REFERENCES plans(id),
    amount              NUMERIC(12,2) NOT NULL CHECK (amount >= 0),
    currency_code       CHAR(3)       NOT NULL DEFAULT 'COP',
    gateway             VARCHAR(20)   NOT NULL CHECK (gateway IN ('WOMPI', 'MERCADOPAGO', 'MANUAL')),
    external_reference  VARCHAR(120)  NOT NULL UNIQUE,
    status              VARCHAR(20)   NOT NULL CHECK (status IN ('PENDING', 'PAID', 'FAILED')),
    paid_at             TIMESTAMPTZ,
    created_at          TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);

CREATE TABLE payment_webhook_events (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    gateway           VARCHAR(30)  NOT NULL,
    provider_event_id VARCHAR(120) NOT NULL,
    event_type        VARCHAR(80)  NOT NULL,
    payload           JSONB        NOT NULL,
    processed_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    UNIQUE (gateway, provider_event_id)
);
```
