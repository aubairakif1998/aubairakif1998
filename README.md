# Aubair Akif

**Full-stack engineer. I build multi-tenant SaaS, and the integration systems companies run their operations on.**

Six years of shipping software for logistics, public sector, construction, and product companies. Most of that work is cloud services that talk over a message bus: a control plane that owns the data, workers that do one job, and a gateway in front.

**Email:** [aubairakif98@gmail.com](mailto:aubairakif98@gmail.com)

---

## [DotLinQ](https://www.dotlinq.com)

I build [DotLinQ](https://www.dotlinq.com), a multi-tenant EDI platform for logistics, retail, and 3PLs. A customer configures trading partners, channels, mappings, and process flows. The platform receives, validates, transforms, and transmits X12 and EDIFACT on their behalf, and keeps an evidence trail of every exchange.

### Microservices

The product is a set of services, each with one job, behind a YARP gateway.

- **Control plane.** Partnerships, partners, channels, mappings, schedules, and run history. It owns the PostgreSQL database. Schemas split identity, the shared product catalog, and each tenant's data. REST for the portal, gRPC for the workers.
- **Pipeline workers.** Load, validate, transform, convert, pack, import, export, and transmit. Each worker is its own service. They stay stateless and scale on their own queue.
- **AS2 gateway.** The public edge where partners post messages. Signing, encryption, and MDNs happen here.
- **Dynamic routing.** A separate service that reads an inbound file and drops it in the right tenant folder.
- **Portal.** React 19, TypeScript, and Vite. Mapping canvas, process-flow designer, and monitoring for transactions, acknowledgements, and file exchanges. TanStack Query, AG Grid, React Flow, Zod.

### Event-driven architecture

Work moves on Azure Service Bus. A file never rides on the bus. The message carries the storage key. The worker reads the bytes from Blob Storage.

The control plane writes a transactional outbox row in the same database transaction as the business change. A dispatcher publishes that row, retries on failure, and will not mark it sent until the broker accepts it. Workers subscribe to their own queue or topic subscription. A routed file, an inbound AS2 message, and a finished pipeline step are all bus messages.

I put the broker behind a transport interface and shipped a Kafka transport first. Every service now publishes and consumes on Azure Service Bus. Startup rejects any other transport, so a service cannot boot against a leftover Kafka setting.

Hot reads sit in an in-process cache: partnership lookups, routing rules, and which pod a tenant lives on. The cache is filled from the database and dropped when the data changes.

### EDI

X12 sets used in freight and commerce (204, 210, 214, 810, 850, 855, 856, 997, and others), plus EDIFACT. Structural validation against the transaction-set rules, then partner-specific policy. Channels are AS2, SFTP with pinned host keys, and REST. Inbound files can be routed by XPath before a flow picks them up.

### Azure

Microsoft Entra External ID for sign-in. Azure Container Apps, PostgreSQL Flexible Server, Service Bus, Blob Storage, Key Vault, and managed identity. No passwords in the running apps. Infrastructure is Bicep. Images are built once and promoted from staging to production through GitHub Actions. OpenTelemetry on the services.

---

## EDI organization API

A .NET 9 API for standing up a customer organization on an EDI product. PostgreSQL holds organizations, users, and roles. Sign-in is AWS Cognito, with a separate pool path for platform admins and for organization users. Invitations go out through AWS SES. Roles are manager, editor, and viewer, and the API enforces them on the route.

---

## Stack

### Architecture

Microservices · Event-driven architecture · Transactional outbox · Azure Service Bus · Kafka · gRPC · YARP

### Integration

X12 · EDIFACT · AS2 · SFTP · REST adapters · Mapping and business rules · Functional acknowledgements

### Backend

.NET 9 · ASP.NET Core · Entity Framework Core · MediatR · PostgreSQL · Node.js · NestJS

### Frontend

React · TypeScript · Vite · Next.js · TanStack Query · React Flow · AG Grid · Zod · React Hook Form · Tailwind CSS · Radix UI

### Cloud

Azure Container Apps · Azure Functions · Service Bus · Blob Storage · Key Vault · Bicep · Entra External ID · AWS Cognito · AWS SES · Docker · GitHub Actions · OpenTelemetry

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
