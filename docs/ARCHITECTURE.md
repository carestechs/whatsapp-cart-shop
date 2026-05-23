# Architecture

## System Summary

Plataforma multi-tenant de catálogo e checkout via WhatsApp Flows para restaurantes no Brasil. O sistema é composto por um backend .NET (modular monolith), um frontend Angular (dashboard do restaurante), e integração com WhatsApp Cloud API e Asaas para pagamentos. Deploy via Docker Compose.

### Key Architectural Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Architecture style | Modular monolith (.NET) | Boundaries claras entre módulos sem complexidade de microserviços. Módulos extraíveis se necessário |
| Frontend | Angular 20+ SPA com Tailwind CSS 4+ | Dashboard administrativo com estado reativo (Signals). Tailwind para UI rápida e consistente |
| Database | PostgreSQL (EF Core, DbContext por módulo) | Dados relacionais, forte consistência, suporte nativo a UUID e JSONB |
| Messaging channel | WhatsApp Cloud API + Flows | Canal principal do público-alvo. Flows permite experiência estruturada (catálogo, carrinho, checkout) |
| Payments | Asaas (sub-contas + split) | Menor fricção de onboarding para restaurantes, PIX + cartão, marketplace nativo |
| Auth | JWT Bearer tokens | Stateless, adequado para SPA + API. Access token curto + refresh token rotativo |
| Deployment | Docker Compose | Dev: PostgreSQL local. Prod: API + frontend em containers separados na mesma rede |
| Multi-tenancy | Schema compartilhado com tenant_id | Simples para v1. Cada restaurante identificado por tenant_id em todas as tabelas |

## Technology Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Frontend** | Angular 20+, Tailwind CSS 4+, Angular Signals | Dashboard do restaurante (cardápio, pedidos, configurações) |
| **Backend** | .NET 10+, ASP.NET Core, EF Core | API REST, business logic, webhook handlers |
| **Data** | PostgreSQL | Armazenamento primário (catálogo, pedidos, tenants, usuários) |
| **Messaging** | WhatsApp Cloud API, WhatsApp Flows | Canal do consumidor — catálogo, carrinho, checkout |
| **Payments** | Asaas API | Cobranças (PIX, cartão), sub-contas por restaurante, split de pagamentos |
| **Auth** | JWT Bearer (ASP.NET Core Identity) | Autenticação do dashboard. Access + refresh tokens |
| **Infrastructure** | Docker, Docker Compose, Nginx | Containerização, reverse proxy, SPA serving |

## Component Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        WhatsApp Cloud API                       │
│                    (Webhooks + Flows Engine)                     │
└────────────────────────────┬────────────────────────────────────┘
                             │ webhooks
                             ▼
┌─────────────────┐   ┌──────────────────────────────────────────┐
│   Angular SPA   │──▶│              .NET API Host               │
│   (Dashboard)   │   │           (Composition Root)              │
│                 │   │                                          │
│  • Cardápio     │   │  ┌────────────┐  ┌────────────────────┐  │
│  • Pedidos      │   │  │  Identity  │  │     Catalog        │  │
│  • Config       │   │  │  Module    │  │     Module         │  │
│                 │   │  └────────────┘  └────────────────────┘  │
└─────────────────┘   │  ┌────────────┐  ┌────────────────────┐  │
                      │  │  Orders    │  │    WhatsApp        │  │
                      │  │  Module    │  │    Module          │  │
                      │  └────────────┘  └────────────────────┘  │
                      │  ┌────────────┐  ┌────────────────────┐  │
                      │  │  Payments  │  │    Tenants         │  │
                      │  │  Module    │  │    Module          │  │
                      │  └────────────┘  └────────────────────┘  │
                      └──────────────────┬───────────────────────┘
                                         │
                          ┌──────────────┼──────────────┐
                          ▼              ▼              ▼
                   ┌────────────┐ ┌────────────┐ ┌──────────┐
                   │ PostgreSQL │ │  Asaas API │ │ WhatsApp │
                   │            │ │ (Payments) │ │ Cloud API│
                   └────────────┘ └────────────┘ └──────────┘
```

### Module Descriptions

**Identity Module** (`WhatsAppCartShop.Modules.Identity`)
- **Purpose:** Autenticação e autorização de usuários do dashboard
- **Responsibilities:** Registro, login, JWT token management, refresh tokens, perfis de usuário
- **Key Dependencies:** ASP.NET Core Identity, PostgreSQL

**Catalog Module** (`WhatsAppCartShop.Modules.Catalog`)
- **Purpose:** Gerenciamento do cardápio do restaurante
- **Responsibilities:** CRUD de categorias e itens, preços, disponibilidade, imagens, ordenação
- **Key Dependencies:** PostgreSQL. Cross-module: Tenants (by ID)

**Orders Module** (`WhatsAppCartShop.Modules.Orders`)
- **Purpose:** Processamento e acompanhamento de pedidos
- **Responsibilities:** Criação de pedidos (a partir do checkout WhatsApp), status lifecycle (confirmado → preparando → saiu → entregue), histórico
- **Key Dependencies:** PostgreSQL. Cross-module: Catalog (by ID), Payments (by ID), Tenants (by ID)

**WhatsApp Module** (`WhatsAppCartShop.Modules.WhatsApp`)
- **Purpose:** Integração com WhatsApp Cloud API e Flows
- **Responsibilities:** Webhook handling (mensagens recebidas), envio de mensagens, montagem de Flows (catálogo, carrinho, checkout), notificações ao restaurante
- **Key Dependencies:** WhatsApp Cloud API. Cross-module: Catalog (by ID), Orders (via contracts)

**Payments Module** (`WhatsAppCartShop.Modules.Payments`)
- **Purpose:** Integração com Asaas para cobranças e sub-contas
- **Responsibilities:** Criação de sub-contas (onboarding do restaurante), geração de cobranças (PIX, cartão), webhook de confirmação de pagamento, split de pagamentos
- **Key Dependencies:** Asaas API. Cross-module: Orders (via contracts), Tenants (by ID)

**Tenants Module** (`WhatsAppCartShop.Modules.Tenants`)
- **Purpose:** Gerenciamento de tenants (restaurantes)
- **Responsibilities:** CRUD de restaurantes, configurações por tenant (horário, endereço, taxa de entrega), onboarding flow, vinculação com sub-conta Asaas e número WhatsApp
- **Key Dependencies:** PostgreSQL. Cross-module: nenhum (módulo raiz)

## Solution Structure

```
WhatsAppCartShop/
├── WhatsAppCartShop.sln
├── Dockerfile
├── docker-compose.yml                          # Dev: PostgreSQL only
├── docker-compose.prod.yml                     # Prod: API + frontend
├── .env.example
│
├── src/
│   ├── WhatsAppCartShop.Api/                   # Thin API host (composition root)
│   │   ├── Program.cs
│   │   ├── appsettings.json
│   │   └── WhatsAppCartShop.Api.csproj
│   │
│   ├── WhatsAppCartShop.Contracts/             # Shared interfaces and DTOs
│   │   ├── IOrderService.cs
│   │   ├── ICatalogService.cs
│   │   └── WhatsAppCartShop.Contracts.csproj
│   │
│   ├── WhatsAppCartShop.Modules.Identity/
│   │   ├── Controllers/
│   │   ├── Services/
│   │   ├── Entities/
│   │   ├── DTOs/
│   │   ├── IdentityDbContext.cs
│   │   └── IdentityModuleExtensions.cs
│   │
│   ├── WhatsAppCartShop.Modules.Tenants/
│   │   ├── Controllers/
│   │   ├── Services/
│   │   ├── Entities/
│   │   ├── DTOs/
│   │   ├── TenantsDbContext.cs
│   │   └── TenantsModuleExtensions.cs
│   │
│   ├── WhatsAppCartShop.Modules.Catalog/
│   │   ├── Controllers/
│   │   ├── Services/
│   │   ├── Entities/
│   │   ├── DTOs/
│   │   ├── CatalogDbContext.cs
│   │   └── CatalogModuleExtensions.cs
│   │
│   ├── WhatsAppCartShop.Modules.Orders/
│   │   ├── Controllers/
│   │   ├── Services/
│   │   ├── Entities/
│   │   ├── DTOs/
│   │   ├── OrdersDbContext.cs
│   │   └── OrdersModuleExtensions.cs
│   │
│   ├── WhatsAppCartShop.Modules.WhatsApp/
│   │   ├── Controllers/
│   │   ├── Services/
│   │   ├── Entities/
│   │   ├── DTOs/
│   │   ├── WhatsAppDbContext.cs
│   │   └── WhatsAppModuleExtensions.cs
│   │
│   └── WhatsAppCartShop.Modules.Payments/
│       ├── Controllers/
│       ├── Services/
│       ├── Entities/
│       ├── DTOs/
│       ├── PaymentsDbContext.cs
│       └── PaymentsModuleExtensions.cs
│
├── client/                                     # Angular SPA (Dashboard)
│   ├── src/
│   │   ├── app/
│   │   │   ├── core/                           # Guards, interceptors, auth service
│   │   │   ├── shared/                         # Reusable standalone components
│   │   │   ├── features/
│   │   │   │   ├── auth/
│   │   │   │   ├── catalog/
│   │   │   │   ├── orders/
│   │   │   │   └── settings/
│   │   │   ├── app.component.ts
│   │   │   ├── app.config.ts
│   │   │   └── app.routes.ts
│   │   ├── styles.css                          # Tailwind imports only
│   │   └── index.html
│   ├── Dockerfile
│   ├── nginx.conf
│   └── package.json
│
└── tests/
    ├── WhatsAppCartShop.Modules.Catalog.Tests/
    ├── WhatsAppCartShop.Modules.Orders.Tests/
    └── WhatsAppCartShop.Modules.Payments.Tests/
```

## Data Flow

### Consumer Order Flow (WhatsApp → System)

1. Cliente manda mensagem para o WhatsApp do restaurante
2. WhatsApp Cloud API envia webhook para WhatsApp Module
3. WhatsApp Module identifica o tenant pelo número, carrega catálogo via Catalog contracts
4. WhatsApp Module monta e envia Flow de catálogo ao cliente
5. Cliente navega pelo catálogo, adiciona itens ao carrinho, faz checkout no Flow
6. WhatsApp Module recebe dados do checkout, cria pedido via Orders contracts
7. Orders Module cria pedido e solicita cobrança via Payments contracts
8. Payments Module cria cobrança no Asaas (PIX QR code ou link de cartão)
9. WhatsApp Module envia dados de pagamento ao cliente + notifica restaurante
10. Asaas envia webhook de confirmação de pagamento → Payments Module atualiza status → Orders Module atualiza pedido

### Dashboard Flow (Angular → API)

1. Restaurante faz login no dashboard (Identity Module → JWT)
2. Angular envia requests autenticados para a API (Bearer token)
3. Tenant ID é extraído do JWT, filtrando todos os dados por restaurante
4. CRUD de cardápio (Catalog Module), visualização de pedidos (Orders Module), configurações (Tenants Module)

## Integration Points

| Service | Purpose | Auth Method | Failure Strategy |
|---------|---------|-------------|------------------|
| WhatsApp Cloud API | Envio/recebimento de mensagens e Flows. Identificação de usuários via BSUID (Business Scoped User ID) com fallback para phone number | Bearer token (System User Token) | Retry com backoff exponencial |
| Asaas API | Cobranças (PIX, cartão), sub-contas, webhooks de pagamento | API key (por ambiente) | Retry + pedido em status "aguardando pagamento" |

## Security Architecture

- **Authentication:** JWT Bearer tokens para o dashboard. Access token (15-60 min) + refresh token rotativo. WhatsApp webhook verificado por assinatura (X-Hub-Signature-256)
- **Authorization:** Role-based — `owner` (dono do restaurante) com acesso total ao seu tenant. Tenant isolation via tenant_id em todas as queries
- **Data Protection:** Dados do cartão nunca tocam nosso sistema — Asaas processa diretamente. Senhas com hash (ASP.NET Core Identity). HTTPS obrigatório
- **API Security:** Rate limiting nos endpoints públicos (webhooks). CORS restrito ao domínio do dashboard. Validação de input em todos os endpoints
- **Multi-tenancy:** Todas as queries filtradas por tenant_id. Um restaurante nunca vê dados de outro. Tenant ID vem do JWT, não do request body

## WhatsApp User Identification (BSUID)

WhatsApp is transitioning from phone numbers to **Business Scoped User IDs (BSUIDs)** for user identification in the Business API. Timeline:

- **April 2026:** BSUIDs appearing in webhook payloads (new `user_id` field)
- **May 2026:** BSUID-based message sending enabled
- **June 2026:** Users can adopt @usernames and hide their phone number. `wa_id`/`from` may contain a BSUID instead of a phone number

**Architecture implications:**
- Store both `bsuid` and `phone_number` per customer contact. BSUID is the primary identifier; phone number is optional (user may hide it)
- BSUID format: 2-letter country code + period + up to 128 alphanumeric characters (e.g., `BR.1A2B3C4D5E6F7G8H9I0J`). Scoped per business portfolio — same user gets different BSUIDs for different businesses
- Webhook handlers must read the `user_id` field (BSUID) alongside `wa_id`/`from`
- Message sending must support targeting by BSUID
- Do not assume `wa_id`/`from` is always a phone number — add format detection
- Delivery address collection happens in the checkout Flow, not derived from phone number

## Cross-Cutting Patterns

- **Naming translation:** C# PascalCase → snake_case no banco (EF Core convention) → camelCase no JSON (System.Text.Json)
- **Time handling:** UTC DateTimeOffset no backend, timestamptz no PostgreSQL, conversão para horário local no frontend
- **ID strategy:** UUIDs em todas as entidades. Gerados no C#, armazenados como uuid no PostgreSQL, serializados como string no JSON
- **Module isolation:** Cada módulo é um .csproj com seu próprio DbContext. Cross-module por ID + interface no Contracts project
- **Error handling:** RFC 7807 Problem Details para todos os erros. Global exception handler no API host
- **Environment config:** Variáveis de ambiente para tudo. Connection strings via URLs. .env para dev, env vars do orquestrador para prod

## AI Task Generation Notes

- **Respect module boundaries.** Each module is a separate .csproj. No cross-module entity references — use IDs and contracts
- **Controllers are thin.** All business logic in service classes. Controllers only validate input and call services
- **DTOs at the boundary.** Never expose EF entities via API. Mapping happens in the service layer
- **Async all the way.** All I/O operations use async/await. Service methods have Async suffix
- **Tenant isolation is mandatory.** Every query must filter by tenant_id. Every new entity must include tenant_id
- **Follow the established data flow.** WhatsApp → WhatsApp Module → Orders → Payments. Don't shortcut module boundaries
- **BSUID-first for WhatsApp users.** Always store and index by BSUID. Phone number is secondary and may not be available. Never assume `wa_id`/`from` is a phone number
