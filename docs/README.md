# Documentación del Proyecto — SaaS Barberías Multi-Tenant

Índice maestro de especificaciones técnicas y funcionales del sistema. Cada carpeta contiene el documento fuente en **Markdown (`.md`)** y su versión entregable en **Microsoft Word (`.docx`)**.

| # | Carpeta | Documento | Descripción | Formatos |
| :--- | :--- | :--- | :--- | :--- |
| **01** | `01-historias-usuario/` | Historias de Usuario | 54 historias de usuario (`HU-01` a `HU-54`) en 7 módulos funcionales | [Markdown](./01-historias-usuario/historias-de-usuario.md) · [Word](./01-historias-usuario/historias-de-usuario.docx) |
| **02** | `02-srs/` | Especificación de Requerimientos (IEEE 830) | Alcance V1/V2, matriz RBAC, trazabilidad `HU → RF` y `RNF` cuantificables | [Markdown](./02-srs/srs.md) · [Word](./02-srs/srs.docx) |
| **03** | `03-arquitectura/` | Arquitectura de Software | Diagramas C4/Secuencia, Hexagonal + DDD, Next.js BFF, seguridad y flujo Git | [Markdown](./03-arquitectura/arquitectura.md) · [Word](./03-arquitectura/arquitectura.docx) |
| **04** | `04-modelo-datos/` | Modelo de Datos PostgreSQL 16 | Diagrama ER, diccionario de datos, inmutabilidad y script Flyway `V1__init_schema.sql` | [Markdown](./04-modelo-datos/modelo-datos.md) · [Word](./04-modelo-datos/modelo-datos.docx) |
| **05** | `05-contrato-api-plan/` | Contrato API REST y Plan por Sprints | Endpoints `/api/*`, payloads JSON, RFC 7807 y backlog de Issues para 3 devs | [Markdown](./05-contrato-api-plan/contrato-api-plan.md) · [Word](./05-contrato-api-plan/contrato-api-plan.docx) |
