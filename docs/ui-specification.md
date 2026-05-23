# UI Specification

## Overview

The Angular dashboard is the restaurant owner's management interface for the WhatsApp-based ordering platform. It covers restaurant setup, catalog management, order monitoring, and system configuration. The consumer-facing experience (catalog browsing, cart, checkout) happens entirely inside WhatsApp Flows and is not part of this specification.

The dashboard targets 10 screens across 4 feature areas (auth, catalog, orders, settings) using a dark-themed "Bold Startup" design profile with orange as the primary action color. The primary interaction paradigm is a sidebar navigation shell with mobile-first responsive layout.

### Key UI Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Component library | Custom with Tailwind CSS | Full control over dark theme, no library conflicts, smaller bundle |
| Layout pattern | Sidebar + main content | Navigation density appropriate for management dashboard |
| Styling approach | Tailwind CSS 4+ utility-only | Consistency, rapid iteration, dark theme tokens via CSS custom properties |
| Responsive strategy | Mobile-first | Restaurant owners manage from phone primarily (persona: "Seu Carlos") |
| State management | Angular Signals | Built-in reactivity, no external state library needed |
| Template strategy | Separate template files (templateUrl) | Separation of concerns, cleaner components |

## Design System

### Brand Colors

| Token | Hex | Tailwind | Usage |
|-------|-----|----------|-------|
| `primary` | #EA580C | `orange-600` | CTAs, primary buttons, highlights, active nav items |
| `primary-light` | #FB923C | `orange-400` | Hover states on primary elements |
| `primary-dark` | #C2410C | `orange-700` | Active/pressed states on primary elements |
| `secondary` | #06B6D4 | `cyan-500` | Accent color, links, secondary actions |
| `surface` | #1E1E2E | — | Page background, app shell background |
| `surface-container` | #2A2A3C | — | Card backgrounds, sidebar background, input backgrounds |
| `surface-bright` | #363649 | — | Hover backgrounds, skeleton loading placeholders |
| `on-surface` | #F1F5F9 | `slate-100` | Primary text on dark surfaces |
| `on-surface-secondary` | #94A3B8 | `slate-400` | Secondary text, labels, placeholders |
| `border` | #475569 | `slate-600` | Card borders, dividers (typically with opacity) |
| `success` | #22C55E | `green-500` | Success states, "delivered" status, "open" toggle |
| `warning` | #EAB308 | `yellow-500` | Warning states, "preparing" status |
| `error` | #EF4444 | `red-500` | Error states, "cancelled" status, destructive actions |

### Typography Scale

| Level | Size | Weight | Line Height | Usage |
|-------|------|--------|-------------|-------|
| `h1` | 1.875rem (30px) | 700 (bold) | 2.25rem | Page titles |
| `h2` | 1.5rem (24px) | 600 (semibold) | 2rem | Section headings, card titles |
| `h3` | 1.25rem (20px) | 600 (semibold) | 1.75rem | Subsection headings |
| `body` | 1rem (16px) | 400 (regular) | 1.5rem | Body text, form labels |
| `body-sm` | 0.875rem (14px) | 400 (regular) | 1.25rem | Table cells, secondary info |
| `caption` | 0.75rem (12px) | 400 (regular) | 1rem | Timestamps, metadata, badges |

**Font family:** Inter (loaded via Google Fonts or self-hosted). Fallback: `system-ui, -apple-system, sans-serif`.

### Spacing Scale

| Token | Value | Usage |
|-------|-------|-------|
| `space-1` | 0.25rem (4px) | Badge padding, tight gaps |
| `space-2` | 0.5rem (8px) | Internal component padding, icon gaps |
| `space-3` | 0.75rem (12px) | Input padding, compact card padding |
| `space-4` | 1rem (16px) | Standard card padding, form field gaps |
| `space-6` | 1.5rem (24px) | Section gaps, card margins |
| `space-8` | 2rem (32px) | Page-level padding (mobile) |
| `space-12` | 3rem (48px) | Page-level padding (desktop) |

### Border Radius

| Token | Value | Usage |
|-------|-------|-------|
| `rounded-md` | 0.375rem | Buttons, inputs, badges |
| `rounded-lg` | 0.5rem | Cards, dialogs |
| `rounded-xl` | 0.75rem | Large cards, modals |
| `rounded-full` | 9999px | Avatars, toggle dots |

### Shadows

| Token | Value | Usage |
|-------|-------|-------|
| `shadow-card` | `0 1px 3px rgba(0,0,0,0.3), 0 1px 2px rgba(0,0,0,0.2)` | Card elevation on dark surface |
| `shadow-dropdown` | `0 4px 6px rgba(0,0,0,0.4)` | Dropdowns, popovers |
| `shadow-modal` | `0 10px 25px rgba(0,0,0,0.5)` | Modal dialogs |

### Component Patterns

| UI Need | Implementation | Notes |
|---------|---------------|-------|
| Buttons (primary) | `bg-orange-600 hover:bg-orange-400 active:bg-orange-700 text-white rounded-md px-4 py-2 font-semibold transition hover:scale-[1.02]` | Scale effect on hover |
| Buttons (secondary) | `border border-slate-600 text-slate-100 hover:bg-surface-bright rounded-md px-4 py-2` | Ghost/outline style |
| Buttons (danger) | `bg-red-500/20 text-red-400 border border-red-500/40 hover:bg-red-500/30 rounded-md px-4 py-2` | Destructive actions |
| Text inputs | `bg-surface-container border border-slate-600/50 text-slate-100 placeholder:text-slate-400 rounded-md px-3 py-2 focus:border-orange-500 focus:ring-1 focus:ring-orange-500` | Dark input fields |
| Cards | `bg-surface-container border border-slate-600/30 rounded-lg shadow-card hover:border-orange-500/40 transition` | Hover reveals primary border |
| Toggle switch | Custom toggle — `bg-slate-600` off, `bg-green-500` on, with white dot | Used for availability, isOpen |
| Badges | `px-2 py-0.5 rounded-full text-xs font-medium` with status-specific colors | See StatusBadge component |

### State Patterns

| State | Pattern | Key Constraints | Visual Treatment |
|-------|---------|----------------|------------------|
| Loading (skeleton) | Skeleton placeholders with `bg-surface-bright animate-pulse rounded` | Match real content dimensions exactly — same height, width, and spacing | Blocks replacing text lines, image areas, and stat numbers |
| Loading (action) | Inline spinner on buttons, button disabled during action | Use only for user-initiated actions, never for page loads. Spinner replaces button text | `<svg class="animate-spin h-5 w-5">` inside button, `opacity-50 pointer-events-none` on button |
| Empty | Centered layout: icon (text-slate-400, 48px) + heading (text-on-surface, h3) + description (text-on-surface-secondary, body-sm) + primary CTA button (orange) | Always include heading and CTA. Icon is optional but recommended | Vertically and horizontally centered in the content area |
| Error | Inline banner: `bg-red-500/20 border border-red-500/40 rounded-lg p-4` with error icon, human-readable message (text-slate-100), and retry button (secondary style) | Never show raw error messages or stack traces. Always offer a retry action | Banner appears inline where the content would be, not as a toast |
| Disabled | `opacity-50 pointer-events-none` on interactive elements | Used during loading actions and for permission-restricted controls | Cursor changes to `not-allowed` |

### Responsive Breakpoints

| Breakpoint | Width | Tailwind Prefix | Layout Behavior |
|------------|-------|-----------------|-----------------|
| Mobile | < 640px | (base) | Single column, bottom tab bar, stacked cards, full-width forms |
| Tablet | 640px - 1023px | `sm:`, `md:` | Collapsed sidebar (hamburger toggle), 2-column grids where appropriate |
| Desktop | 1024px+ | `lg:`, `xl:` | Full sidebar visible, multi-column layouts, side-by-side panels |

**Responsive Strategy:** Mobile-first. Base styles target mobile; larger layouts are added with `sm:`, `md:`, `lg:` prefixes.

## Screen Inventory

| # | Screen Name | Route | Auth Required | Parent Layout | Primary User Action |
|---|-------------|-------|---------------|---------------|---------------------|
| 1 | Login | `/login` | No | Public | Authenticate with email + password |
| 2 | Register | `/register` | No | Public | Create account + restaurant |
| 3 | Dashboard Home | `/` | Yes | App Shell | View today's orders, quick stats |
| 4 | Catalog Categories | `/catalog` | Yes | App Shell | Manage categories (list, reorder, create, edit) |
| 5 | Catalog Items | `/catalog/:categoryId` | Yes | App Shell | Manage items (list, create, edit, toggle availability) |
| 6 | Orders List | `/orders` | Yes | App Shell | Browse orders with status filters |
| 7 | Order Detail | `/orders/:id` | Yes | App Shell | View order details, advance status |
| 8 | Settings Restaurant | `/settings` | Yes (Owner) | App Shell | Edit restaurant profile, hours, delivery |
| 9 | Settings WhatsApp | `/settings/whatsapp` | Yes (Owner) | App Shell | Connect WhatsApp Business number |
| 10 | Settings Payments | `/settings/payments` | Yes (Owner) | App Shell | View Asaas sub-account status, payment config |

## Shared Layouts

### App Shell (Authenticated)

```
Desktop (lg:)
┌──────────────────────────────────────────────────────────────────┐
│  Header                                                          │
│  [Logo/Name]          [Restaurant Name]    [isOpen toggle] [👤]  │
├────────────┬─────────────────────────────────────────────────────┤
│  Sidebar   │  Main Content Area                                  │
│  w-64      │  px-6 lg:px-12 py-6                                 │
│            │                                                     │
│  ● Home    │  ┌─ Page Title ─────────────────────────────────┐   │
│  ● Catalog │  │                                              │   │
│  ● Orders  │  │  [Page content via <router-outlet>]          │   │
│  ● Settings│  │                                              │   │
│            │  └──────────────────────────────────────────────┘   │
│            │                                                     │
└────────────┴─────────────────────────────────────────────────────┘

Mobile (base)
┌──────────────────────────────────┐
│  Header                          │
│  [Logo]  [Restaurant] [isOpen] [👤]│
├──────────────────────────────────┤
│  Main Content Area               │
│  px-4 py-4                       │
│                                  │
│  [Page content via router]       │
│                                  │
│                                  │
├──────────────────────────────────┤
│  Bottom Tab Bar (fixed)          │
│  [Home] [Catalog] [Orders] [Settings]│
└──────────────────────────────────┘
```

**Header component:** `AppHeaderComponent`
- Height: 64px (h-16)
- Background: `bg-surface-container border-b border-slate-600/30`
- Contents:
  - Left: App logo (icon or wordmark, links to `/`)
  - Center: Restaurant name (text-slate-100, font-semibold, truncated on mobile)
  - Right: isOpen toggle (green/gray, calls `PATCH /api/tenants/me`), user avatar dropdown (profile, logout)

**Sidebar component:** `SidebarComponent`
- Width: 256px (w-64), hidden below `lg:` breakpoint
- Background: `bg-surface-container border-r border-slate-600/30`
- Nav items: icon + label, `text-slate-400` default, `text-orange-500 bg-orange-500/10` active
- Items: Home (LayoutDashboard icon), Catalog (UtensilsCrossed), Orders (ClipboardList), Settings (Settings)
- Settings expands to show sub-items: Restaurant, WhatsApp, Payments

**Bottom Tab Bar component:** `BottomTabBarComponent`
- Visible only below `lg:` breakpoint
- Fixed to bottom, height: 64px
- Background: `bg-surface-container border-t border-slate-600/30`
- 4 tabs: Home, Catalog, Orders, Settings — icon + label, same active state as sidebar

**Component hierarchy:**

```
AppComponent
├── AppHeaderComponent
│   ├── Logo
│   ├── RestaurantNameDisplay
│   ├── IsOpenToggle
│   └── UserMenuDropdown
├── SidebarComponent (lg: only)
│   └── NavItemComponent (×4, Settings has sub-items)
├── <router-outlet> (main content)
└── BottomTabBarComponent (mobile only)
```

### Public Layout (Unauthenticated)

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│              bg-surface (full viewport)                       │
│                                                              │
│              ┌──────────────────────┐                        │
│              │  bg-surface-container │                        │
│              │  rounded-xl shadow    │                        │
│              │  max-w-md mx-auto     │                        │
│              │  p-8                  │                        │
│              │                      │                        │
│              │  [App Logo]          │                        │
│              │  [Heading]           │                        │
│              │  [Auth Form]         │                        │
│              │  [Footer Link]       │                        │
│              │                      │                        │
│              └──────────────────────┘                        │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

**Component hierarchy:**

```
PublicLayoutComponent
├── Logo (centered, larger variant)
└── <router-outlet> (login or register form)
```

## Screen Specifications

### 1. Login

**Route:** `/login`
**Auth:** Public (redirect to `/` if already authenticated)
**Layout:** Public

#### Layout Sketch

```
┌──────────────────────────────────────────────────────────────┐
│                      bg-surface                               │
│                                                              │
│              ┌────────────────────────┐                      │
│              │      [App Logo]        │                      │
│              │   "Entrar na conta"    │                      │
│              │                        │                      │
│              │  Email                 │                      │
│              │  [________________]    │                      │
│              │                        │                      │
│              │  Senha                 │                      │
│              │  [________________] 👁  │                      │
│              │                        │                      │
│              │  [   Entrar        ]   │  ← primary button   │
│              │                        │                      │
│              │  Não tem conta?         │                      │
│              │  Cadastre-se  ← link   │                      │
│              └────────────────────────┘                      │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

#### Component Hierarchy

```
LoginPage
├── Logo
├── LoginFormComponent
│   ├── EmailInput
│   ├── PasswordInput (with visibility toggle)
│   ├── SubmitButton
│   └── ValidationMessages
└── RegisterLink
```

#### Component to API Mapping

| Component | Data Needed | API Endpoint | Trigger |
|-----------|-------------|-------------|---------|
| LoginFormComponent | — | `POST /api/auth/login` | Form submit |

#### States

| State | Condition | UI Behavior |
|-------|-----------|-------------|
| **Default** | Page loaded | Show empty form, "Entrar" button enabled |
| **Loading** | Login request in flight | Spinner on "Entrar" button, form inputs disabled |
| **Error (credentials)** | 401 response | Inline error banner above form: "Email ou senha incorretos" |
| **Error (network)** | Network failure | Inline error banner: "Erro de conexao. Tente novamente." with retry |
| **Validation** | Invalid input | Per-field error messages below inputs (red text) |

#### User Interactions

| Action | UI Element | Result | API Call |
|--------|-----------|--------|----------|
| Fill email | Text input | Updates form state | None |
| Fill password | Text input | Updates form state | None |
| Toggle password visibility | Eye icon button | Show/hide password text | None |
| Submit form | "Entrar" button | Validate form, call API, store JWT, redirect to `/` | `POST /api/auth/login` `{ email, password }` |
| Click "Cadastre-se" | Link | Navigate to `/register` | None |

---

### 2. Register

**Route:** `/register`
**Auth:** Public (redirect to `/` if already authenticated)
**Layout:** Public

#### Layout Sketch

```
┌──────────────────────────────────────────────────────────────┐
│                      bg-surface                               │
│                                                              │
│              ┌────────────────────────┐                      │
│              │      [App Logo]        │                      │
│              │   "Criar sua conta"    │                      │
│              │                        │                      │
│              │  --- Seus dados ---    │                      │
│              │  Nome completo         │                      │
│              │  [________________]    │                      │
│              │  Email                 │                      │
│              │  [________________]    │                      │
│              │  Senha                 │                      │
│              │  [________________]    │                      │
│              │                        │                      │
│              │  --- Restaurante ---   │                      │
│              │  Nome do restaurante   │                      │
│              │  [________________]    │                      │
│              │  Telefone (WhatsApp)   │                      │
│              │  [________________]    │                      │
│              │                        │                      │
│              │  [ Criar conta     ]   │  ← primary button   │
│              │                        │                      │
│              │  Ja tem conta?          │                      │
│              │  Entrar  ← link        │                      │
│              └────────────────────────┘                      │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

#### Component Hierarchy

```
RegisterPage
├── Logo
├── RegisterFormComponent
│   ├── SectionHeader ("Seus dados")
│   ├── NameInput
│   ├── EmailInput
│   ├── PasswordInput (with visibility toggle)
│   ├── SectionHeader ("Restaurante")
│   ├── RestaurantNameInput
│   ├── PhoneInput (with mask for Brazilian format)
│   ├── SubmitButton
│   └── ValidationMessages
└── LoginLink
```

#### Component to API Mapping

| Component | Data Needed | API Endpoint | Trigger |
|-----------|-------------|-------------|---------|
| RegisterFormComponent | — | `POST /api/auth/register` | Form submit |

#### States

| State | Condition | UI Behavior |
|-------|-----------|-------------|
| **Default** | Page loaded | Show empty form, "Criar conta" button enabled |
| **Loading** | Register request in flight | Spinner on button, form disabled |
| **Error (conflict)** | 409 response (email exists) | Inline error on email field: "Este email ja esta em uso" |
| **Error (validation)** | 400 response | Per-field error messages from server |
| **Error (network)** | Network failure | Inline error banner with retry |
| **Success** | 201 response | Auto-login and redirect to `/` |

#### User Interactions

| Action | UI Element | Result | API Call |
|--------|-----------|--------|----------|
| Fill fields | Text inputs | Updates form state, live validation | None |
| Submit form | "Criar conta" button | Validate, call API, auto-login, redirect to `/` | `POST /api/auth/register` `{ name, email, password, restaurantName, phone }` |
| Click "Entrar" | Link | Navigate to `/login` | None |

---

### 3. Dashboard Home

**Route:** `/`
**Auth:** Required
**Layout:** App Shell

#### Layout Sketch

```
┌──────────────────────────────────────────────────────────────┐
│  "Dashboard"  (h1)                          [Date: Hoje]     │
│                                                              │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│  │ Pedidos   │ │ Receita  │ │ Ticket   │ │ Novos    │       │
│  │ hoje      │ │ hoje     │ │ medio    │ │ clientes │       │
│  │   12      │ │ R$847    │ │ R$70,58  │ │    4     │       │
│  │  ▲ +20%   │ │  ▲ +15%  │ │  ▼ -5%  │ │  ▲ +33%  │       │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘       │
│                                                              │
│  ┌─ Pedidos recentes ──────────────────── [Ver todos →] ─┐  │
│  │                                                        │  │
│  │  ┌─ OrderCard ──────────────────────────────────────┐  │  │
│  │  │ #1042  Maria Silva  3 itens  R$89,90  Preparando │  │  │
│  │  └──────────────────────────────────────────────────┘  │  │
│  │  ┌─ OrderCard ──────────────────────────────────────┐  │  │
│  │  │ #1041  Joao Santos  1 item   R$35,00  Confirmado │  │  │
│  │  └──────────────────────────────────────────────────┘  │  │
│  │  ┌─ OrderCard ──────────────────────────────────────┐  │  │
│  │  │ #1040  Ana Costa   5 itens  R$142,00  Entregue   │  │  │
│  │  └──────────────────────────────────────────────────┘  │  │
│  │                                                        │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
└──────────────────────────────────────────────────────────────┘

Mobile: stat cards in 2x2 grid, order cards stack full-width
```

#### Component Hierarchy

```
DashboardHomePage
├── PageHeader ("Dashboard")
├── StatsGridComponent
│   ├── StatCardComponent (orders today)
│   ├── StatCardComponent (revenue today)
│   ├── StatCardComponent (avg ticket)
│   └── StatCardComponent (new customers)
├── RecentOrdersSectionComponent
│   ├── SectionHeader ("Pedidos recentes" + "Ver todos" link)
│   └── OrderCardComponent (×N, max 5)
└── (Empty/Loading/Error states)
```

#### Component to API Mapping

| Component | Data Needed | API Endpoint | Trigger |
|-----------|-------------|-------------|---------|
| StatsGridComponent | Today's stats (orders count, revenue, avg ticket, new customers) | `GET /api/orders/stats?period=today` | On page load |
| RecentOrdersSectionComponent | Last 5 orders | `GET /api/orders?page=1&pageSize=5&sort=createdAt:desc` | On page load |

#### States

| State | Condition | UI Behavior |
|-------|-----------|-------------|
| **Default** | Data loaded | Show stat cards with numbers and trends, recent orders list |
| **Loading** | APIs in flight | 4 skeleton stat cards (pulse rectangles), 3 skeleton order cards |
| **Empty** | No orders today | Stat cards show zeros (no trend arrows). Orders section shows EmptyState: "Nenhum pedido ainda hoje" + "Os pedidos dos seus clientes vao aparecer aqui" |
| **Error** | API failed | Inline error banner with retry button in place of content |

#### User Interactions

| Action | UI Element | Result | API Call |
|--------|-----------|--------|----------|
| Click "Ver todos" | Link in section header | Navigate to `/orders` | None |
| Click an OrderCard | OrderCard row | Navigate to `/orders/:id` | None |
| Pull to refresh (mobile) | Swipe down gesture | Reload stats and orders | Re-fetch both endpoints |

---

### 4. Catalog Categories

**Route:** `/catalog`
**Auth:** Required
**Layout:** App Shell

#### Layout Sketch

```
┌──────────────────────────────────────────────────────────────┐
│  "Cardapio"  (h1)                       [+ Nova Categoria]  │
│                                                              │
│  ┌─ Category List ─────────────────────────────────────────┐ │
│  │                                                         │ │
│  │  ☰  [img] Hamburgeres        8 itens    [Edit] [Drag]  │ │
│  │  ─────────────────────────────────────────────────────  │ │
│  │  ☰  [img] Bebidas             12 itens   [Edit] [Drag]  │ │
│  │  ─────────────────────────────────────────────────────  │ │
│  │  ☰  [img] Sobremesas          4 itens    [Edit] [Drag]  │ │
│  │  ─────────────────────────────────────────────────────  │ │
│  │  ☰  [img] Combos              3 itens    [Edit] [Drag]  │ │
│  │                                                         │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌─ Create/Edit Category (slide-over panel) ───────────────┐ │
│  │  "Nova Categoria" / "Editar Categoria"                  │ │
│  │                                                         │ │
│  │  Nome                                                   │ │
│  │  [________________]                                     │ │
│  │                                                         │ │
│  │  Imagem (opcional)                                      │ │
│  │  [Upload area / preview]                                │ │
│  │                                                         │ │
│  │  [Cancelar]  [Salvar]                                   │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

#### Component Hierarchy

```
CatalogCategoriesPage
├── PageHeader ("Cardapio" + "Nova Categoria" button)
├── CategoryListComponent
│   └── CategoryRowComponent (×N, draggable for reorder)
│       ├── DragHandle
│       ├── CategoryImage (thumbnail)
│       ├── CategoryName
│       ├── ItemCount
│       └── EditButton
├── CategoryFormPanelComponent (slide-over from right)
│   ├── PanelHeader (title + close button)
│   ├── NameInput
│   ├── ImageUploadComponent
│   ├── DeleteButton (edit mode only, opens ConfirmDialog)
│   └── ActionButtons (Cancel, Save)
└── ConfirmDialogComponent (delete confirmation)
```

#### Component to API Mapping

| Component | Data Needed | API Endpoint | Trigger |
|-----------|-------------|-------------|---------|
| CategoryListComponent | All categories with item counts | `GET /api/catalog/categories` | On page load |
| CategoryFormPanelComponent (create) | — | `POST /api/catalog/categories` | Save button |
| CategoryFormPanelComponent (edit) | Category details | `GET /api/catalog/categories/:id` | Open edit panel |
| CategoryFormPanelComponent (update) | — | `PUT /api/catalog/categories/:id` | Save button |
| CategoryFormPanelComponent (delete) | — | `DELETE /api/catalog/categories/:id` | Confirm delete |
| CategoryListComponent (reorder) | — | `PATCH /api/catalog/categories/reorder` | Drop after drag |
| ImageUploadComponent | — | `POST /api/catalog/images` | File selected |

#### States

| State | Condition | UI Behavior |
|-------|-----------|-------------|
| **Default** | Categories loaded | List of category rows, ordered by sort position |
| **Loading** | API in flight | 4 skeleton rows (pulse: drag handle + image placeholder + text block + button) |
| **Empty** | No categories | EmptyState: utensils icon + "Nenhuma categoria" + "Crie sua primeira categoria para comecar a montar o cardapio" + "Nova Categoria" CTA |
| **Error** | API failed | Inline error banner with retry |
| **Saving** | Create/update in flight | Spinner on "Salvar" button, form disabled |

#### User Interactions

| Action | UI Element | Result | API Call |
|--------|-----------|--------|----------|
| Click "+ Nova Categoria" | Primary button | Open slide-over panel with empty form | None |
| Click Edit on a row | Edit icon button | Open slide-over panel pre-filled with category data | `GET /api/catalog/categories/:id` |
| Click category name/row | Category row | Navigate to `/catalog/:categoryId` (items list) | None |
| Drag and drop category | Drag handle | Reorder list, update sort positions | `PATCH /api/catalog/categories/reorder` `{ orderedIds: [...] }` |
| Save category | "Salvar" button | Validate form, call API, close panel, refresh list | `POST` or `PUT /api/catalog/categories/:id` |
| Delete category | "Excluir" button in panel | Open ConfirmDialog: "Excluir categoria? Todos os itens desta categoria serao excluidos." | `DELETE /api/catalog/categories/:id` on confirm |
| Upload image | File input / drop zone | Preview image, upload to server | `POST /api/catalog/images` |
| Cancel | "Cancelar" button | Close panel, discard changes | None |

---

### 5. Catalog Items

**Route:** `/catalog/:categoryId`
**Auth:** Required
**Layout:** App Shell

#### Layout Sketch

```
┌──────────────────────────────────────────────────────────────┐
│  [← Cardapio]  "Hamburgeres"  (h1)        [+ Novo Item]    │
│                                                              │
│  ┌─────────────────┐  ┌─────────────────┐                   │
│  │ [image]         │  │ [image]         │                   │
│  │ X-Burguer       │  │ X-Salada        │                   │
│  │ R$ 28,90        │  │ R$ 32,90        │                   │
│  │ [🟢 Disponivel] │  │ [🔴 Indisponivel]│                   │
│  │ [Editar]        │  │ [Editar]        │                   │
│  └─────────────────┘  └─────────────────┘                   │
│  ┌─────────────────┐  ┌─────────────────┐                   │
│  │ [image]         │  │ [image]         │                   │
│  │ X-Bacon         │  │ X-Tudo          │                   │
│  │ R$ 35,90        │  │ R$ 42,90        │                   │
│  │ [🟢 Disponivel] │  │ [🟢 Disponivel] │                   │
│  │ [Editar]        │  │ [Editar]        │                   │
│  └─────────────────┘  └─────────────────┘                   │
│                                                              │
│  ┌─ Create/Edit Item (slide-over panel) ───────────────────┐ │
│  │  "Novo Item" / "Editar Item"                            │ │
│  │                                                         │ │
│  │  Nome             [________________]                    │ │
│  │  Descricao        [________________]  (textarea)        │ │
│  │  Preco (R$)       [________________]  (number)          │ │
│  │  Imagem           [Upload / preview]                    │ │
│  │  Disponivel       [toggle]                              │ │
│  │                                                         │ │
│  │  [Excluir]  [Cancelar]  [Salvar]                        │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                              │
└──────────────────────────────────────────────────────────────┘

Mobile: single column of cards
Desktop: 2-3 column grid (lg:grid-cols-2 xl:grid-cols-3)
```

#### Component Hierarchy

```
CatalogItemsPage
├── PageHeader (back link to /catalog + category name + "Novo Item" button)
├── ItemsGridComponent
│   └── MenuItemCardComponent (×N)
│       ├── ItemImage (or placeholder)
│       ├── ItemName
│       ├── ItemPrice
│       ├── AvailabilityToggle
│       └── EditButton
├── ItemFormPanelComponent (slide-over from right)
│   ├── PanelHeader
│   ├── NameInput
│   ├── DescriptionTextarea
│   ├── PriceInput (currency masked, BRL)
│   ├── ImageUploadComponent
│   ├── AvailabilityToggle
│   ├── DeleteButton (edit mode only)
│   └── ActionButtons (Cancel, Save)
└── ConfirmDialogComponent (delete confirmation)
```

#### Component to API Mapping

| Component | Data Needed | API Endpoint | Trigger |
|-----------|-------------|-------------|---------|
| PageHeader | Category name | `GET /api/catalog/categories/:categoryId` | On page load |
| ItemsGridComponent | Items in category | `GET /api/catalog/categories/:categoryId/items` | On page load |
| MenuItemCardComponent (toggle) | — | `PATCH /api/catalog/items/:id` `{ available: bool }` | Toggle click |
| ItemFormPanelComponent (create) | — | `POST /api/catalog/categories/:categoryId/items` | Save button |
| ItemFormPanelComponent (edit) | Item details | `GET /api/catalog/items/:id` | Open edit panel |
| ItemFormPanelComponent (update) | — | `PUT /api/catalog/items/:id` | Save button |
| ItemFormPanelComponent (delete) | — | `DELETE /api/catalog/items/:id` | Confirm delete |
| ImageUploadComponent | — | `POST /api/catalog/images` | File selected |

#### States

| State | Condition | UI Behavior |
|-------|-----------|-------------|
| **Default** | Items loaded | Grid of MenuItemCards |
| **Loading** | API in flight | Grid of 4 skeleton cards (pulse: image placeholder + 2 text lines + toggle) |
| **Empty** | No items in category | EmptyState: plate icon + "Nenhum item nesta categoria" + "Adicione itens para seus clientes pedirem pelo WhatsApp" + "Novo Item" CTA |
| **Error** | API failed | Inline error banner with retry |
| **Saving** | Create/update in flight | Spinner on "Salvar" button, form disabled |

#### User Interactions

| Action | UI Element | Result | API Call |
|--------|-----------|--------|----------|
| Click back arrow | "← Cardapio" link | Navigate to `/catalog` | None |
| Click "+ Novo Item" | Primary button | Open slide-over panel with empty form | None |
| Toggle availability | Toggle switch on card | Immediate toggle with optimistic update | `PATCH /api/catalog/items/:id` `{ available: bool }` |
| Click "Editar" on card | Edit button | Open slide-over panel pre-filled | `GET /api/catalog/items/:id` |
| Save item | "Salvar" button | Validate, call API, close panel, refresh grid | `POST` or `PUT` |
| Delete item | "Excluir" button | Open ConfirmDialog: "Excluir item? Ele sera removido do cardapio." | `DELETE /api/catalog/items/:id` on confirm |
| Upload image | File input / drop zone | Preview image, upload | `POST /api/catalog/images` |

---

### 6. Orders List

**Route:** `/orders`
**Auth:** Required
**Layout:** App Shell

#### Layout Sketch

```
┌──────────────────────────────────────────────────────────────┐
│  "Pedidos"  (h1)                                             │
│                                                              │
│  ┌─ Status Filters (horizontal scroll on mobile) ──────────┐ │
│  │ [Todos (24)] [Confirmado (3)] [Preparando (5)]          │ │
│  │ [Saiu (2)] [Entregue (12)] [Cancelado (2)]              │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌─ OrderCard ─────────────────────────────────────────────┐ │
│  │  #1042          2 min atras                              │ │
│  │  Maria Silva    3 itens    R$ 89,90    [● Preparando]   │ │
│  └─────────────────────────────────────────────────────────┘ │
│  ┌─ OrderCard ─────────────────────────────────────────────┐ │
│  │  #1041          5 min atras                              │ │
│  │  Joao Santos    1 item     R$ 35,00    [● Confirmado]   │ │
│  └─────────────────────────────────────────────────────────┘ │
│  ┌─ OrderCard ─────────────────────────────────────────────┐ │
│  │  #1040          15 min atras                             │ │
│  │  Ana Costa      5 itens    R$ 142,00   [● Saiu p/ ent.] │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌─ Pagination ────────────────────────────────────────────┐ │
│  │  [← Anterior]  Pagina 1 de 5  [Proxima →]              │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                              │
└──────────────────────────────────────────────────────────────┘

Real-time: new orders appear at top with brief highlight animation
```

#### Component Hierarchy

```
OrdersListPage
├── PageHeader ("Pedidos")
├── StatusFilterBarComponent
│   └── FilterChipComponent (×6: todos, confirmado, preparando, saiu, entregue, cancelado)
├── OrderListComponent
│   └── OrderCardComponent (×N)
│       ├── OrderNumber + Timestamp
│       ├── CustomerName
│       ├── ItemCount + Total
│       └── StatusBadgeComponent
├── PaginationComponent
│   ├── PreviousButton
│   ├── PageInfo
│   └── NextButton
└── (Empty/Loading/Error states)
```

#### Component to API Mapping

| Component | Data Needed | API Endpoint | Trigger |
|-----------|-------------|-------------|---------|
| StatusFilterBarComponent | Order counts by status | `GET /api/orders/counts` | On page load |
| OrderListComponent | Paginated orders | `GET /api/orders?page=1&pageSize=20&status=:filter` | On page load, filter change, page change |
| Real-time updates | New order notifications | WebSocket or SSE `/api/orders/stream` | Persistent connection |

#### States

| State | Condition | UI Behavior |
|-------|-----------|-------------|
| **Default** | Orders loaded | List of OrderCards with pagination |
| **Loading** | API in flight | 5 skeleton order cards (pulse: text blocks in card layout) |
| **Empty (all)** | No orders at all | EmptyState: clipboard icon + "Nenhum pedido ainda" + "Quando seus clientes fizerem pedidos pelo WhatsApp, eles aparecerao aqui" |
| **Empty (filtered)** | No orders matching filter | EmptyState: filter icon + "Nenhum pedido com status [status]" + "Tente outro filtro" |
| **Error** | API failed | Inline error banner with retry |
| **New order** | Real-time new order | OrderCard appears at top with `animate-pulse` border-orange-500 for 3 seconds |

#### User Interactions

| Action | UI Element | Result | API Call |
|--------|-----------|--------|----------|
| Click filter chip | FilterChipComponent | Filter orders by status, reset to page 1 | `GET /api/orders?status=:filter&page=1` |
| Click OrderCard | OrderCard row | Navigate to `/orders/:id` | None |
| Click "Proxima" | Pagination button | Load next page | `GET /api/orders?page=:next` |
| Click "Anterior" | Pagination button | Load previous page | `GET /api/orders?page=:prev` |

---

### 7. Order Detail

**Route:** `/orders/:id`
**Auth:** Required
**Layout:** App Shell

#### Layout Sketch

```
┌──────────────────────────────────────────────────────────────┐
│  [← Pedidos]  "Pedido #1042"  (h1)     [● Preparando]      │
│                                                              │
│  ┌─ Status Actions ────────────────────────────────────────┐ │
│  │  Confirmado → [Preparando] → Saiu p/ entrega → Entregue│ │
│  │                     ↑                                    │ │
│  │              status atual                                │ │
│  │                                                          │ │
│  │  [ Avancar para "Saiu para entrega" ]  ← primary btn    │ │
│  │  [ Cancelar pedido ]                   ← danger btn     │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌─ Order Items ───────────────────────────────────────────┐ │
│  │  2x  X-Burguer              R$ 57,80                    │ │
│  │  1x  Coca-Cola 350ml        R$ 7,00                     │ │
│  │  1x  Batata Frita           R$ 15,00                    │ │
│  │  ─────────────────────────────────────                  │ │
│  │  Subtotal                   R$ 79,80                    │ │
│  │  Taxa de entrega            R$ 10,00                    │ │
│  │  Total                      R$ 89,80                    │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌─ Customer Info ─────────────────────────────────────────┐ │
│  │  Maria Silva                                            │ │
│  │  WhatsApp: +55 11 99999-1234  [Abrir WhatsApp]          │ │
│  │  Endereco: Rua X, 123 - Bairro Y                       │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌─ Payment Info ──────────────────────────────────────────┐ │
│  │  Metodo: PIX    Status: Pago    ID: pay_abc123          │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌─ Timeline ──────────────────────────────────────────────┐ │
│  │  ● 14:32  Pedido recebido                               │ │
│  │  ● 14:33  Pagamento confirmado                          │ │
│  │  ● 14:35  Confirmado pelo restaurante                   │ │
│  │  ● 14:40  Preparando                                    │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                              │
└──────────────────────────────────────────────────────────────┘

Mobile: all sections stack vertically, full width
Desktop: 2-column layout — items + actions on left, customer + payment + timeline on right
```

#### Component Hierarchy

```
OrderDetailPage
├── PageHeader (back link + order number + StatusBadge)
├── StatusActionsComponent
│   ├── StatusProgressBar (visual step indicator)
│   ├── AdvanceStatusButton (primary, shows next status)
│   └── CancelOrderButton (danger, opens ConfirmDialog)
├── OrderItemsListComponent
│   ├── OrderItemRowComponent (×N)
│   │   ├── Quantity
│   │   ├── ItemName
│   │   └── LineTotal
│   └── OrderTotalsComponent (subtotal, delivery fee, total)
├── CustomerInfoComponent
│   ├── CustomerName
│   ├── WhatsAppNumber (with "Abrir WhatsApp" link)
│   └── DeliveryAddress
├── PaymentInfoComponent
│   ├── PaymentMethod
│   ├── PaymentStatus
│   └── PaymentId
├── OrderTimelineComponent
│   └── TimelineEntryComponent (×N)
│       ├── Timestamp
│       └── EventDescription
└── ConfirmDialogComponent (status change + cancel confirmation)
```

#### Component to API Mapping

| Component | Data Needed | API Endpoint | Trigger |
|-----------|-------------|-------------|---------|
| OrderDetailPage | Full order details | `GET /api/orders/:id` | On page load |
| StatusActionsComponent (advance) | — | `PATCH /api/orders/:id/status` `{ status: "next" }` | Advance button click |
| StatusActionsComponent (cancel) | — | `PATCH /api/orders/:id/status` `{ status: "cancelled" }` | Cancel confirmed |

#### States

| State | Condition | UI Behavior |
|-------|-----------|-------------|
| **Default** | Order loaded | All sections rendered with data |
| **Loading** | API in flight | Skeleton layout: status bar + 3 item rows + info cards, all pulse |
| **Error** | API failed | Inline error banner with retry |
| **Updating** | Status change in flight | Spinner on action button, other actions disabled |
| **Terminal** | Order is "entregue" or "cancelado" | Status actions hidden, timeline complete |

#### User Interactions

| Action | UI Element | Result | API Call |
|--------|-----------|--------|----------|
| Click back arrow | "← Pedidos" link | Navigate to `/orders` | None |
| Click advance status | Primary button | ConfirmDialog: "Avancar para [next status]?" → on confirm, update status | `PATCH /api/orders/:id/status` |
| Click cancel order | Danger button | ConfirmDialog: "Cancelar pedido #X? Esta acao nao pode ser desfeita." → on confirm, cancel | `PATCH /api/orders/:id/status` `{ status: "cancelled" }` |
| Click "Abrir WhatsApp" | Link/button | Open `https://wa.me/55XXXXXXXXXXX` in new tab | None |

---

### 8. Settings Restaurant

**Route:** `/settings`
**Auth:** Required (Owner role)
**Layout:** App Shell

#### Layout Sketch

```
┌──────────────────────────────────────────────────────────────┐
│  "Configuracoes"  (h1)                                       │
│                                                              │
│  ┌─ Settings Tabs ─────────────────────────────────────────┐ │
│  │  [Restaurante]  [WhatsApp]  [Pagamentos]                │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌─ Restaurant Profile ────────────────────────────────────┐ │
│  │                                                         │ │
│  │  Nome do restaurante                                    │ │
│  │  [________________]                                     │ │
│  │                                                         │ │
│  │  Descricao                                              │ │
│  │  [________________]  (textarea)                         │ │
│  │                                                         │ │
│  │  Telefone                                               │ │
│  │  [________________]                                     │ │
│  │                                                         │ │
│  │  Endereco                                               │ │
│  │  [________________]  (rua, numero, bairro, cidade, CEP) │ │
│  │                                                         │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌─ Business Hours ────────────────────────────────────────┐ │
│  │  Segunda    [09:00] - [22:00]  [toggle on]              │ │
│  │  Terca      [09:00] - [22:00]  [toggle on]              │ │
│  │  Quarta     [09:00] - [22:00]  [toggle on]              │ │
│  │  Quinta     [09:00] - [22:00]  [toggle on]              │ │
│  │  Sexta      [09:00] - [23:00]  [toggle on]              │ │
│  │  Sabado     [10:00] - [23:00]  [toggle on]              │ │
│  │  Domingo    [10:00] - [20:00]  [toggle off]             │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌─ Delivery Config ──────────────────────────────────────┐  │
│  │  Taxa de entrega (R$)      [________________]           │  │
│  │  Tempo estimado (min)      [________________]           │  │
│  │  Pedido minimo (R$)        [________________]           │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                              │
│  [   Salvar alteracoes   ]  ← primary button                │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

#### Component Hierarchy

```
SettingsRestaurantPage
├── PageHeader ("Configuracoes")
├── SettingsTabsComponent (Restaurant | WhatsApp | Payments)
├── RestaurantProfileFormComponent
│   ├── NameInput
│   ├── DescriptionTextarea
│   ├── PhoneInput
│   └── AddressFieldsComponent (street, number, neighborhood, city, zipCode)
├── BusinessHoursComponent
│   └── DayHoursRowComponent (×7)
│       ├── DayLabel
│       ├── OpenTimeInput
│       ├── CloseTimeInput
│       └── EnabledToggle
├── DeliveryConfigComponent
│   ├── DeliveryFeeInput (currency)
│   ├── EstimatedTimeInput (minutes)
│   └── MinOrderInput (currency)
└── SaveButton
```

#### Component to API Mapping

| Component | Data Needed | API Endpoint | Trigger |
|-----------|-------------|-------------|---------|
| RestaurantProfileFormComponent | Restaurant details | `GET /api/tenants/me` | On page load |
| BusinessHoursComponent | Business hours | `GET /api/tenants/me` (included in tenant data) | On page load |
| DeliveryConfigComponent | Delivery config | `GET /api/tenants/me` (included in tenant data) | On page load |
| SaveButton | — | `PUT /api/tenants/me` | Save button click |

#### States

| State | Condition | UI Behavior |
|-------|-----------|-------------|
| **Default** | Data loaded | Form pre-filled with current settings |
| **Loading** | API in flight | Skeleton form fields (pulse text inputs, toggles) |
| **Error (load)** | GET failed | Inline error banner with retry |
| **Saving** | PUT in flight | Spinner on "Salvar" button, form disabled |
| **Error (save)** | PUT failed | Error banner below form: "Erro ao salvar. Tente novamente." |
| **Success (save)** | PUT succeeded | Brief success toast/banner: "Configuracoes salvas com sucesso" (auto-dismiss 3s) |
| **Dirty** | Unsaved changes | "Salvar" button becomes enabled (disabled when clean) |

#### User Interactions

| Action | UI Element | Result | API Call |
|--------|-----------|--------|----------|
| Edit any field | Form inputs | Mark form as dirty, enable save button | None |
| Toggle day enabled | Toggle switch per day | Enable/disable time inputs for that day | None |
| Click "Salvar alteracoes" | Primary button | Validate all fields, save to API | `PUT /api/tenants/me` `{ name, description, phone, address, businessHours, deliveryConfig }` |
| Navigate to WhatsApp tab | Tab | Navigate to `/settings/whatsapp` | None |
| Navigate to Payments tab | Tab | Navigate to `/settings/payments` | None |
| Navigate away with dirty form | Browser/app navigation | Show ConfirmDialog: "Sair sem salvar? Suas alteracoes serao perdidas." | None |

---

### 9. Settings WhatsApp

**Route:** `/settings/whatsapp`
**Auth:** Required (Owner role)
**Layout:** App Shell

#### Layout Sketch

```
┌──────────────────────────────────────────────────────────────┐
│  "Configuracoes"  (h1)                                       │
│                                                              │
│  ┌─ Settings Tabs ─────────────────────────────────────────┐ │
│  │  [Restaurante]  [WhatsApp]  [Pagamentos]                │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌─ Connection Status ─────────────────────────────────────┐ │
│  │                                                         │ │
│  │  Status: [● Conectado] / [● Desconectado]               │ │
│  │  Numero: +55 11 99999-0000                              │ │
│  │  WhatsApp Business ID: wba_xxxxx                        │ │
│  │                                                         │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌─ Setup Instructions (when disconnected) ────────────────┐ │
│  │                                                         │ │
│  │  "Para conectar seu WhatsApp Business:"                 │ │
│  │                                                         │ │
│  │  1. Tenha uma conta WhatsApp Business API               │ │
│  │  2. Insira seu Phone Number ID e token abaixo           │ │
│  │                                                         │ │
│  │  Phone Number ID                                        │ │
│  │  [________________________]                             │ │
│  │                                                         │ │
│  │  Access Token                                           │ │
│  │  [________________________]                             │ │
│  │                                                         │ │
│  │  Webhook Verify Token                                   │ │
│  │  [________________________]  [Copiar]                   │ │
│  │                                                         │ │
│  │  Webhook URL                                            │ │
│  │  [https://api.xxx/webhooks/whatsapp]  [Copiar]          │ │
│  │                                                         │ │
│  │  [  Conectar  ]  ← primary button                      │ │
│  │                                                         │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌─ Test Connection (when connected) ──────────────────────┐ │
│  │  [ Enviar mensagem de teste ]  ← secondary button       │ │
│  │  "Envia uma mensagem para seu proprio numero"           │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

#### Component Hierarchy

```
SettingsWhatsAppPage
├── PageHeader ("Configuracoes")
├── SettingsTabsComponent (Restaurant | WhatsApp | Payments)
├── ConnectionStatusComponent
│   ├── StatusIndicator (green dot = connected, gray dot = disconnected)
│   ├── PhoneNumber (when connected)
│   └── BusinessId (when connected)
├── WhatsAppSetupFormComponent (when disconnected or editing)
│   ├── InstructionsList
│   ├── PhoneNumberIdInput
│   ├── AccessTokenInput
│   ├── WebhookVerifyTokenDisplay (read-only + copy button)
│   ├── WebhookUrlDisplay (read-only + copy button)
│   └── ConnectButton
└── TestConnectionComponent (when connected)
    ├── SendTestButton
    └── TestResultMessage
```

#### Component to API Mapping

| Component | Data Needed | API Endpoint | Trigger |
|-----------|-------------|-------------|---------|
| ConnectionStatusComponent | WhatsApp config status | `GET /api/whatsapp/config` | On page load |
| WhatsAppSetupFormComponent | Webhook URL + verify token (generated) | `GET /api/whatsapp/config` | On page load |
| ConnectButton | — | `POST /api/whatsapp/config` `{ phoneNumberId, accessToken }` | Connect click |
| TestConnectionComponent | — | `POST /api/whatsapp/test` | Test button click |

#### States

| State | Condition | UI Behavior |
|-------|-----------|-------------|
| **Connected** | WhatsApp configured and verified | Green status dot, phone number displayed, test button available |
| **Disconnected** | No WhatsApp config | Gray status dot, setup form visible with instructions |
| **Loading** | API in flight | Skeleton status card + form fields |
| **Connecting** | POST config in flight | Spinner on "Conectar" button, form disabled |
| **Error (connect)** | Config save failed | Error banner: "Nao foi possivel conectar. Verifique os dados e tente novamente." |
| **Error (test)** | Test message failed | Error banner below test button: "Erro ao enviar mensagem de teste" |
| **Test success** | Test message sent | Success message: "Mensagem de teste enviada com sucesso!" |

#### User Interactions

| Action | UI Element | Result | API Call |
|--------|-----------|--------|----------|
| Fill Phone Number ID | Text input | Updates form state | None |
| Fill Access Token | Text input | Updates form state | None |
| Copy webhook URL | Copy button | Copy to clipboard, brief "Copiado!" tooltip | None |
| Copy verify token | Copy button | Copy to clipboard, brief "Copiado!" tooltip | None |
| Click "Conectar" | Primary button | Validate, save config, verify connection | `POST /api/whatsapp/config` |
| Click "Enviar mensagem de teste" | Secondary button | Send test message to own number | `POST /api/whatsapp/test` |

---

### 10. Settings Payments

**Route:** `/settings/payments`
**Auth:** Required (Owner role)
**Layout:** App Shell

#### Layout Sketch

```
┌──────────────────────────────────────────────────────────────┐
│  "Configuracoes"  (h1)                                       │
│                                                              │
│  ┌─ Settings Tabs ─────────────────────────────────────────┐ │
│  │  [Restaurante]  [WhatsApp]  [Pagamentos]                │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌─ Asaas Account Status ──────────────────────────────────┐ │
│  │                                                         │ │
│  │  Sub-conta Asaas: [● Ativa] / [● Pendente] / [● Nao criada] │
│  │  ID: sub_xxxxx (when active)                            │ │
│  │  Wallet ID: wal_xxxxx (when active)                     │ │
│  │                                                         │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌─ Onboarding Form (when sub-account not created) ───────┐  │
│  │                                                         │  │
│  │  "Para receber pagamentos, precisamos dos seus dados:"  │  │
│  │                                                         │  │
│  │  CPF ou CNPJ          [________________]                │  │
│  │  Nome / Razao social  [________________]                │  │
│  │  Email                [________________]                │  │
│  │  Celular              [________________]                │  │
│  │  Faturamento mensal   [dropdown]                        │  │
│  │                                                         │  │
│  │  --- Endereco ---                                       │  │
│  │  CEP                  [________] (auto-fill on blur)    │  │
│  │  Rua                  [________________]                │  │
│  │  Numero               [________]                        │  │
│  │  Complemento          [________________]                │  │
│  │  Bairro               [________________]                │  │
│  │                                                         │  │
│  │  [  Criar sub-conta  ]  ← primary button                │  │
│  │                                                         │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌─ Payment Methods (when active) ─────────────────────────┐ │
│  │                                                         │ │
│  │  Metodos aceitos:                                       │ │
│  │  [x] PIX                                                │ │
│  │  [x] Cartao de credito                                  │ │
│  │  [x] Pagamento na entrega                               │ │
│  │                                                         │ │
│  │  [  Salvar  ]                                           │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

#### Component Hierarchy

```
SettingsPaymentsPage
├── PageHeader ("Configuracoes")
├── SettingsTabsComponent (Restaurant | WhatsApp | Payments)
├── AsaasAccountStatusComponent
│   ├── StatusIndicator (green = active, yellow = pending, gray = not created)
│   ├── SubAccountId (when active)
│   └── WalletId (when active)
├── AsaasOnboardingFormComponent (when no sub-account)
│   ├── CpfCnpjInput (with mask and validation)
│   ├── NameInput
│   ├── EmailInput
│   ├── PhoneInput
│   ├── RevenueDropdown
│   ├── AddressFieldsComponent (CEP with auto-fill, street, number, complement, neighborhood)
│   └── CreateSubAccountButton
└── PaymentMethodsComponent (when sub-account active)
    ├── PixCheckbox
    ├── CreditCardCheckbox
    ├── CashOnDeliveryCheckbox
    └── SaveButton
```

#### Component to API Mapping

| Component | Data Needed | API Endpoint | Trigger |
|-----------|-------------|-------------|---------|
| AsaasAccountStatusComponent | Sub-account status | `GET /api/payments/config` | On page load |
| AsaasOnboardingFormComponent | — | `POST /api/payments/sub-account` | Create button |
| PaymentMethodsComponent | Current payment method config | `GET /api/payments/config` | On page load |
| PaymentMethodsComponent (save) | — | `PUT /api/payments/config` `{ methods: [...] }` | Save button |
| AddressFieldsComponent (CEP) | Address from CEP | `GET /api/address/cep/:cep` (or external ViaCEP) | CEP input blur |

#### States

| State | Condition | UI Behavior |
|-------|-----------|-------------|
| **Not created** | No Asaas sub-account | Gray status, onboarding form visible |
| **Pending** | Sub-account created but under review | Yellow status, "Sua conta esta em analise pela Asaas" message, payment methods disabled |
| **Active** | Sub-account approved | Green status, payment methods config visible and editable |
| **Loading** | API in flight | Skeleton status card + form |
| **Creating** | POST sub-account in flight | Spinner on button, form disabled |
| **Error (create)** | Sub-account creation failed | Error banner with specific message (e.g., "CPF invalido") |
| **Saving** | PUT config in flight | Spinner on save button |

#### User Interactions

| Action | UI Element | Result | API Call |
|--------|-----------|--------|----------|
| Fill CPF/CNPJ | Masked input | Live validation (CPF: 11 digits, CNPJ: 14 digits) | None |
| Fill CEP and blur | Text input | Auto-fill street, neighborhood from CEP lookup | `GET /api/address/cep/:cep` |
| Click "Criar sub-conta" | Primary button | Validate, create sub-account on Asaas | `POST /api/payments/sub-account` |
| Toggle payment method | Checkbox | Enable/disable method (at least one required) | None |
| Click "Salvar" | Primary button | Save payment method config | `PUT /api/payments/config` |

---

## Shared Components

### StatusBadge

**Used in:** Orders List, Order Detail, Dashboard Home
**Description:** Displays order status as a colored pill badge.

| Input | Type | Description |
|-------|------|-------------|
| `status` | `OrderStatus` (signal input) | The order status to display |

| Status | Label | Colors |
|--------|-------|--------|
| `confirmed` | Confirmado | `bg-blue-500/20 text-blue-400 border-blue-500/40` |
| `preparing` | Preparando | `bg-yellow-500/20 text-yellow-400 border-yellow-500/40` |
| `out_for_delivery` | Saiu p/ entrega | `bg-orange-500/20 text-orange-400 border-orange-500/40` |
| `delivered` | Entregue | `bg-green-500/20 text-green-400 border-green-500/40` |
| `cancelled` | Cancelado | `bg-red-500/20 text-red-400 border-red-500/40` |

**Structure:** `<span class="px-2.5 py-0.5 rounded-full text-xs font-medium border [status-colors]">{{ label }}</span>`

---

### MenuItemCard

**Used in:** Catalog Items
**Description:** Displays a catalog item as a card with image, name, price, and availability toggle.

| Name | Direction | Type | Description |
|------|-----------|------|-------------|
| `item` | Input | `MenuItemDto` (signal) | The menu item to display |
| `availabilityToggled` | Output | `EventEmitter<{ id: string, available: boolean }>` | Emitted when toggle changes |
| `editClicked` | Output | `EventEmitter<string>` | Emitted when edit button clicked (item ID) |

**Layout:**

```
┌─────────────────────┐
│  [Image / placeholder] │  160px height, rounded-t-lg, object-cover
│                      │
│  Item Name           │  text-slate-100, font-semibold
│  R$ 28,90            │  text-orange-400, font-semibold
│                      │
│  [🟢 Disponivel]     │  Toggle switch + label
│  [Editar]            │  Secondary button, text-sm
└─────────────────────┘
```

Card: `bg-surface-container border border-slate-600/30 rounded-lg shadow-card hover:border-orange-500/40 transition`

---

### OrderCard

**Used in:** Orders List, Dashboard Home
**Description:** Displays an order summary as a clickable card row.

| Name | Direction | Type | Description |
|------|-----------|------|-------------|
| `order` | Input | `OrderSummaryDto` (signal) | The order to display |
| `clicked` | Output | `EventEmitter<string>` | Emitted on card click (order ID) |

**Layout:**

```
┌───────────────────────────────────────────────────────────┐
│  #1042                                      2 min atras   │
│  Maria Silva      3 itens      R$ 89,90    [● Preparando]│
└───────────────────────────────────────────────────────────┘
```

- Row 1: Order number (`text-slate-100 font-semibold`) + relative timestamp (`text-slate-400 text-xs`)
- Row 2: Customer name (`text-slate-300`) + item count (`text-slate-400`) + total (`text-orange-400 font-semibold`) + StatusBadge
- Card: `bg-surface-container border border-slate-600/30 rounded-lg p-4 hover:border-orange-500/40 cursor-pointer transition`
- New order highlight: `animate-pulse border-orange-500` for 3 seconds

---

### StatCard

**Used in:** Dashboard Home
**Description:** Displays a statistic with label, value, and optional trend indicator.

| Name | Direction | Type | Description |
|------|-----------|------|-------------|
| `label` | Input | `string` (signal) | The stat label (e.g., "Pedidos hoje") |
| `value` | Input | `string` (signal) | The formatted value (e.g., "12", "R$ 847") |
| `trend` | Input | `{ direction: 'up' \| 'down' \| 'neutral', percentage: number } \| null` (signal) | Optional trend compared to previous period |

**Layout:**

```
┌──────────────────┐
│  Pedidos hoje     │  text-slate-400, text-sm
│  12               │  text-slate-100, text-3xl, font-bold
│  ▲ +20%           │  text-green-400 (up) / text-red-400 (down) / text-slate-400 (neutral), text-xs
└──────────────────┘
```

Card: `bg-surface-container border border-slate-600/30 rounded-lg p-4 shadow-card`

---

### ConfirmDialog

**Used in:** Catalog Categories, Catalog Items, Orders, Settings
**Description:** Modal dialog for confirming destructive or significant actions.

| Name | Direction | Type | Description |
|------|-----------|------|-------------|
| `title` | Input | `string` (signal) | Dialog title (e.g., "Excluir categoria?") |
| `message` | Input | `string` (signal) | Description of the action's consequences |
| `confirmLabel` | Input | `string` (signal) | Confirm button text (default: "Confirmar") |
| `confirmVariant` | Input | `'primary' \| 'danger'` (signal) | Button style (default: "danger") |
| `confirmed` | Output | `EventEmitter<void>` | Emitted when confirm clicked |
| `cancelled` | Output | `EventEmitter<void>` | Emitted when cancel clicked or backdrop clicked |

**Layout:**

```
┌─ Backdrop (bg-black/60) ──────────────────────────────────┐
│                                                            │
│         ┌─ Dialog Card ────────────────────────┐           │
│         │  Excluir categoria?                  │           │
│         │                                      │           │
│         │  Todos os itens desta categoria       │           │
│         │  serao excluidos.                    │           │
│         │                                      │           │
│         │       [Cancelar]    [Excluir]        │           │
│         └──────────────────────────────────────┘           │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

- Backdrop: `fixed inset-0 bg-black/60 flex items-center justify-center z-50`
- Card: `bg-surface-container border border-slate-600/30 rounded-xl shadow-modal p-6 max-w-md w-full mx-4`
- Title: `text-slate-100 text-lg font-semibold`
- Message: `text-slate-400 text-sm mt-2`
- Buttons: right-aligned, "Cancelar" (secondary), confirm button (danger or primary per variant)
- Closes on Escape key, backdrop click, or Cancel button

---

### EmptyState

**Used in:** Dashboard Home, Catalog Categories, Catalog Items, Orders List
**Description:** Placeholder shown when a list or section has no data.

| Name | Direction | Type | Description |
|------|-----------|------|-------------|
| `icon` | Input | `string` (signal) | Icon name or SVG reference |
| `heading` | Input | `string` (signal) | Main message (e.g., "Nenhum pedido ainda") |
| `description` | Input | `string` (signal) | Supporting text |
| `ctaLabel` | Input | `string \| null` (signal) | CTA button text (null = no button) |
| `ctaClicked` | Output | `EventEmitter<void>` | Emitted when CTA clicked |

**Layout:**

```
         [Icon]             48px, text-slate-400
    Nenhum pedido ainda     text-slate-100, text-lg, font-semibold, mt-4
    Os pedidos dos seus     text-slate-400, text-sm, mt-2, max-w-sm, text-center
    clientes vao aparecer
    aqui
    [  Ir para cardapio  ]  Primary button (orange), mt-6
```

Container: `flex flex-col items-center justify-center py-16 text-center`

---

## Navigation Map

```
/login          → (auth)  → /
/register       → (auth)  → /

/ (Dashboard Home)
├── → /orders           (via "Ver todos" or sidebar)
│   └── → /orders/:id   (via OrderCard click)
├── → /catalog          (via sidebar)
│   └── → /catalog/:id  (via category click)
└── → /settings         (via sidebar)
    ├── → /settings/whatsapp
    └── → /settings/payments
```

## Route Guard Structure

| Guard | Applied To | Behavior |
|-------|-----------|----------|
| `authGuard` | All routes except `/login`, `/register` | Redirect to `/login` if no valid JWT |
| `guestGuard` | `/login`, `/register` | Redirect to `/` if already authenticated |
| `ownerGuard` | `/settings`, `/settings/whatsapp`, `/settings/payments` | Redirect to `/` if user role is not `owner` |

## HTTP Interceptor

| Interceptor | Purpose |
|------------|---------|
| `authInterceptor` | Attach `Authorization: Bearer <token>` to all API requests |
| `refreshInterceptor` | On 401 response, attempt token refresh via `POST /api/auth/refresh`, retry original request. If refresh fails, redirect to `/login` |
| `tenantInterceptor` | Attach `X-Tenant-Id` header if needed (tenant ID from JWT) |

## Real-Time Updates

**Orders real-time pattern:**
- On the Orders List page and Dashboard Home, maintain a WebSocket or SSE connection to `GET /api/orders/stream`
- When a new order event arrives, prepend the order to the list with a highlight animation (`border-orange-500 animate-pulse` for 3 seconds)
- Play a notification sound (configurable, can be muted)
- If the browser supports it, show a browser notification: "Novo pedido #XXXX"

## Accessibility Notes

- All interactive elements must be keyboard-navigable (tab order, Enter/Space to activate)
- Focus ring: `focus:ring-2 focus:ring-orange-500 focus:ring-offset-2 focus:ring-offset-surface`
- Color contrast: all text meets WCAG AA against dark surfaces (slate-100 on surface = 13.5:1, slate-400 on surface = 5.7:1)
- Toggle switches include aria-label and aria-checked
- Modals trap focus and restore focus on close
- Status badges include `role="status"` and descriptive text (not color-only)
- Form errors linked to inputs via `aria-describedby`

## AI Task Generation Notes

- **Derive component structure** from the Component Hierarchy for each screen
- **Map data requirements** from Component to API Mapping tables
- **Specify all states** — every component must handle loading, empty, and error per the State Patterns section
- **Define interactions precisely** — each maps to a UI element, result, and API call
- **Reuse shared components** (StatusBadge, MenuItemCard, OrderCard, StatCard, ConfirmDialog, EmptyState) before creating new ones
- **Follow the design system** for colors, typography, spacing, and dark theme tokens
- **Reference State Patterns** for consistent loading, empty, and error handling across all screens
- **Follow Responsive Breakpoints** for consistent mobile-first responsive behavior
- **Language:** All UI labels and user-facing text are in Brazilian Portuguese. Component names, code, and docs are in English
- **Angular patterns:** Use standalone components, Signals for state, separate template files (templateUrl), Tailwind utility classes only
- **Slide-over panels** are used for create/edit forms (categories, items) instead of separate pages or modal dialogs — keeps the user in context
- **Settings tabs** share a URL prefix (`/settings/*`) and use a tab component for sub-navigation, not the sidebar

---

## Changelog

| Date | Change | Author |
|------|--------|--------|
| 2026-05-23 | Initial UI specification — all 10 screens, design system, shared components | AI |
