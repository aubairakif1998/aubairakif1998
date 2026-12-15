# Aubair Akif

**Full-stack engineer. I build multi-tenant SaaS and the integration systems companies run their operations on.**

Six years of shipping software for logistics, public sector, construction, and product companies. The work I care about now is B2B document exchange: getting a trading partner's file in, proving it is valid, mapping it, and putting it where the business can use it.

**Email:** [aubairakif98@gmail.com](mailto:aubairakif98@gmail.com)

---

## [DotLinQ](https://www.dotlinq.com)

I build [DotLinQ](https://www.dotlinq.com), a multi-tenant EDI platform for logistics, retail, and 3PLs. A customer configures trading partners, channels, mappings, and process flows. The platform receives, validates, transforms, and transmits X12 and EDIFACT on their behalf, and keeps an evidence trail of every exchange.

The product is a control plane plus a pipeline of workers.

- **Control plane.** Partnerships, partners, channels, mappings, schedules, and run history. PostgreSQL is split so identity, the shared product catalog, and each tenant's data stay apart. Entity Framework Core. REST for the portal, gRPC for the workers.
- **Pipeline.** Load, validate, transform, convert, pack, import, export, transmit. Workers are stateless. Azure Service Bus carries the work. File bytes stay in object storage. The bus carries keys.
- **Partner edge.** AS2 with signing, encryption, and MDNs. SFTP with pinned host keys. REST. Inbound files can be routed by XPath into a tenant's folders before a flow picks them up.
- **EDI.** X12 sets used in freight and commerce (204, 210, 214, 810, 850, 855, 856, 997, and others), plus EDIFACT. Structural validation against the transaction-set rules, then partner-specific policy.
- **Studios.** A mapping canvas and a process-flow designer in the customer portal, plus transaction, acknowledgement, and file-exchange monitoring. React 19, TypeScript, Vite, TanStack Query, AG Grid, React Flow, Zod.
- **Platform.** Microsoft Entra External ID for sign-in. Azure Container Apps, PostgreSQL Flexible Server, Service Bus, Blob Storage, Key Vault, and managed identity. Infrastructure in Bicep. Images built once and promoted from staging to production through GitHub Actions. OpenTelemetry on the services.

---

## Stack

### Integration

X12 · EDIFACT · AS2 · SFTP · REST adapters · Mapping and business rules · Functional acknowledgements

### Backend

.NET 9 · ASP.NET Core · Entity Framework Core · MediatR · gRPC · YARP · PostgreSQL · Node.js · NestJS

### Frontend

React · TypeScript · Vite · Next.js · TanStack Query · React Flow · AG Grid · Zod · React Hook Form · Tailwind CSS · Radix UI

### Cloud

Azure Container Apps · Bicep · Entra External ID · Key Vault · Blob Storage · Service Bus · Docker · GitHub Actions · OpenTelemetry

### Also

Flutter · Firebase · MongoDB · SQL Server · OpenAI APIs

---

## Earlier products

**Transportation management.** Shipments, carriers, loads, audit history, and documents. Next.js, TypeScript, MongoDB, Azure.

**ERP and HRMS.** Employees, attendance, leave, approvals, and digital file movement. .NET, PostgreSQL, React, Azure.

**Construction and real estate.** Plots, unit allocation, payment plans, bookings, and project inventory. A kiln system for production, dispatch, balances, and reporting. React, Next.js, PostgreSQL.

**Fence estimation.** Map-based takeoff: corner posts, measurements, materials. Flutter, Firebase, GIS.

**Community platform.** Rooms, feeds, chat, notifications, profiles. Flutter, Firebase.

**Auto Poster.** Content generation, scheduling, and publishing. Next.js, OpenAI, PostgreSQL.

---

> Technology should simplify business, not complicate it.
