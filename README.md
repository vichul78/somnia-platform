# SOMNIA — Real Estate Platform (Cuenca, Ecuador)

A full-stack real estate platform with AI-powered search, lead intelligence, multi-tier subscriptions, and an admin dashboard. Built originally on Lovable, but **fully portable** to any modern hosting provider.

---

## 🧱 Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 18, Vite 5, TypeScript 5 |
| **Styling** | Tailwind CSS v3, shadcn/ui, Radix UI |
| **Routing** | React Router v6 |
| **State / Data** | TanStack Query, React Context |
| **Backend** | Supabase (Postgres + Auth + Storage + Edge Functions) |
| **AI** | Lovable AI Gateway (Google Gemini, OpenAI GPT) — swappable |
| **3D / Visuals** | three.js, @react-three/fiber, recharts |
| **Forms** | react-hook-form + zod |
| **Testing** | Vitest |

---

## 🚀 Quick Start

### Prerequisites
- Node.js 20+ and `npm` (or `bun`)
- A Supabase project (free tier works)

### 1. Install
```bash
npm install
```

### 2. Configure environment
Create `.env` in the project root:
```env
VITE_SUPABASE_URL="https://YOUR_PROJECT.supabase.co"
VITE_SUPABASE_PUBLISHABLE_KEY="YOUR_ANON_KEY"
VITE_SUPABASE_PROJECT_ID="YOUR_PROJECT_REF"
```
> Get these from Supabase → Project Settings → API.

### 3. Run locally
```bash
npm run dev          # http://localhost:8080
npm run build        # production build → dist/
npm run preview      # preview the production build
npm run lint         # run ESLint
npm run test         # run Vitest
```

---

## 🗄️ Supabase Setup

### Database Tables
The project uses these tables (schemas live in `supabase/migrations/` once you export them):

| Table | Purpose |
|---|---|
| `profiles` | User profile data (linked to `auth.users`) |
| `user_roles` | Role assignments — `admin`, `agente`, `usuario` |
| `properties` | Property listings |
| `projects` | New construction / development projects |
| `property_categories` | Configurable property categories |
| `agents` | Real estate agent directory |
| `leads` | Contact form submissions |
| `lead_reports` | Generated lead intelligence reports (PDF/CSV) |
| `favorites` | Saved properties per user |
| `subscription_plans` | Plan catalogue (Free / Pro / Elite) |
| `user_subscriptions` | Active subscription per user |
| `reference_prices` | Market reference pricing per zone |
| `reference_costs` | Standard transaction cost catalogue |
| `social_links` | Configurable footer social URLs |
| `analytics_events` | Front-end analytics events |

All tables have **Row-Level Security (RLS)** enabled. Policies are documented inline in each migration.

### Database Functions (key ones)
- `has_role(user_id, role)` — role check (security definer)
- `handle_new_user()` — auto-creates profile + assigns Free plan on signup
- `can_create_property(user_id)` / `enforce_property_limit()` — enforces plan limits
- `self_change_plan(plan_id, cycle)` — user-initiated plan switching
- `promote_first_admin()` — bootstraps the first admin (call once after deploy)

### Storage Buckets
| Bucket | Public | Used for |
|---|---|---|
| `property-images` | ✅ Yes | Property photos |
| `lead-reports` | ❌ No | Generated PDF/CSV reports (admin only) |

### Edge Functions
Located in `supabase/functions/`:
- `ai-router` — **Unified AI entry point** (provider-agnostic, used by `generateAIResponse`)
- `ai-assistant` — Conversational property assistant
- `ai-generate-description` — Auto-generates property descriptions
- `ai-search-parser` — Parses natural-language search queries
- `lead-intelligence-report` — Generates lead analytics reports
- `market-insights` — Market trend analysis

Shared code lives in `supabase/functions/_shared/ai/` — see the **AI Providers** section below.

Deploy with:
```bash
supabase functions deploy <function-name>
```

### Required Edge Function Secrets
Set in Supabase → Edge Functions → Secrets:
| Secret | Purpose |
|---|---|
| `LOVABLE_API_KEY` | AI Gateway key (or replace with `OPENAI_API_KEY`/`GEMINI_API_KEY`) |
| `SUPABASE_URL` | Auto-provided |
| `SUPABASE_SERVICE_ROLE_KEY` | Auto-provided |
| `SUPABASE_ANON_KEY` | Auto-provided |

> **Migrating away from Lovable AI?** Edit each function in `supabase/functions/` and replace the `https://ai.gateway.lovable.dev` endpoint + `LOVABLE_API_KEY` with your provider of choice (OpenAI, Anthropic, Google AI Studio).

---

## 🤖 AI Providers (provider-agnostic)

The app supports **four interchangeable AI providers** through a single abstraction:

| Provider | Required secret | Free tier |
|---|---|---|
| Lovable AI Gateway (default) | `LOVABLE_API_KEY` (auto-managed in Lovable Cloud) | Yes |
| OpenAI ChatGPT | `OPENAI_API_KEY` | No |
| Google Gemini | `GEMINI_API_KEY` | Yes |
| Anthropic Claude | `ANTHROPIC_API_KEY` | No |

### Architecture

```
Frontend ──► supabase.functions.invoke("ai-router", { taskType, prompt })
                                │
                                ▼
              supabase/functions/_shared/ai/provider.ts  ← single router
                                │
              ┌─────────────────┼─────────────────┐
              ▼                 ▼                 ▼            ▼
           lovable.ts        openai.ts        gemini.ts   claude.ts
```

- The **frontend never holds AI keys** and never calls model APIs directly.
- All AI flows go through edge functions in `supabase/functions/`.
- Shared logic lives in `supabase/functions/_shared/ai/`:
  - `provider.ts` — `generateAIResponse(...)` router with fallback
  - `openai.ts` / `gemini.ts` / `claude.ts` / `lovable.ts` — per-provider adapters
  - `guards.ts` — caller identification, role/plan rate limiting, DB-driven provider override
  - `types.ts` — shared types (`TaskType`, `AIMessage`, etc.)

### Selecting the active provider

The router resolves the provider in this order (first match wins):

1. Explicit `provider` field on a single call (rarely used).
2. **Admin DB setting** — `site_settings.ai_provider` row, editable at **`/admin/settings/ai-provider`**.
3. `AI_PROVIDER` env var on the backend (`lovable` | `openai` | `gemini` | `claude`).
4. Default: `lovable`.

### Optional automatic fallback

```
AI_PROVIDER_FALLBACK=openai,gemini
```

If the primary provider returns 402/429/5xx, the router transparently retries the next provider whose API key is configured. 4xx auth errors don't trigger fallback. API keys are never logged.

### Configuring the keys

Set them as **edge function secrets** (never in the frontend, never in `.env`):

```bash
# Self-hosted Supabase
supabase secrets set OPENAI_API_KEY=sk-...
supabase secrets set GEMINI_API_KEY=...
supabase secrets set ANTHROPIC_API_KEY=sk-ant-...
supabase secrets set AI_PROVIDER=openai                # optional
supabase secrets set AI_PROVIDER_FALLBACK=lovable      # optional
```

Or via the dashboard: **Edge Functions → Secrets**.
In Lovable: **Connectors → Lovable Cloud → Edge Functions → Secrets**.

### Supported task types

`generateAIResponse({ taskType, prompt, ... })` accepts:

`property_search` · `lead_classification` · `market_insights` · `property_score` · `roi_analysis` · `assistant_chat` · `description_generation`

Each task has a sensible default model per provider in `provider.ts → MODEL_MAP`. Override per-task with env vars like `AI_MODEL_OPENAI_ROI_ANALYSIS=gpt-4o`.

### Security

- Keys live only in backend env vars; the frontend cannot read them.
- `ai-router` checks the caller's session, requires a logged-in user for privileged tasks (`lead_classification`, `roi_analysis`, `property_score`, `description_generation`), and applies a per-user/plan in-memory rate limit (anonymous: 5/min, free: 15, pro: 60, elite: 240, admin: 600).
- Provider errors are logged with status + sanitized message — never the API key.

### Switching providers in 30 seconds

1. Add the new provider's key as an edge function secret.
2. Open `/admin/settings/ai-provider` and pick the provider.
3. Done — every AI feature uses the new provider on the next request.

---

## 🔐 Authentication & Roles

- **Method**: Supabase Auth (email + password). Add Google/Apple in Supabase Dashboard → Authentication → Providers.
- **Roles** (`app_role` enum): `admin`, `agente`, `usuario`
- **Bootstrapping the first admin**: After signing up your first user, run in the Supabase SQL editor:
  ```sql
  SELECT public.promote_first_admin();
  ```
- **Route protection**: see `src/components/ProtectedRoute.tsx` and `src/hooks/useAuth.tsx`.

### Role-based Routing
| Role | Lands on |
|---|---|
| `admin` | `/admin` |
| `agente` | `/dashboard` |
| `usuario` (default) | `/dashboard` (free tier limits) |

---

## 🧩 Where to Edit What

| You want to change… | Edit |
|---|---|
| Header / nav | `src/components/Header.tsx` |
| Footer | `src/components/Footer.tsx` |
| Home page sections | `src/components/HomeSections.tsx`, `AIIntelligenceSections.tsx` |
| Property listings | `src/pages/Propiedades.tsx`, `src/components/PropertyCard.tsx` |
| Property detail | `src/pages/PropiedadDetalle.tsx` |
| User dashboard | `src/pages/dashboard/Dashboard.tsx`, `src/components/dashboard/*` |
| Admin panel | `src/pages/admin/*`, `src/components/admin/*` |
| Subscription plans | Admin UI: `/admin/subscriptions` → table `subscription_plans` |
| Lead system | `src/lib/leads.ts`, `src/components/admin/LeadsAdmin.tsx` |
| AI assistant | `src/components/AssistantWidget.tsx` + `supabase/functions/ai-assistant` |
| Market analysis | `src/hooks/useMarketContext.tsx` + `supabase/functions/market-insights` |
| Social links | Admin UI: `/admin/social-links` → table `social_links` |
| Property categories | Admin UI: `/admin/property-categories` → table `property_categories` |
| Reference prices/costs | `/admin/reference-prices`, `/admin/reference-costs` |
| Design tokens | `src/index.css` (HSL CSS vars) + `tailwind.config.ts` |

### Configurable (NOT hardcoded)
All of the following are stored in the database and editable from the admin panel:
- Social links (Facebook, Instagram, LinkedIn, TikTok)
- Property categories (per operation: comprar / alquilar / estadía temporal)
- Subscription plans, prices, limits, and benefits
- Reference market prices per zone
- Standard transaction costs
- Agents directory

Contact info / brand strings still in code live under `src/components/Footer.tsx` and `src/pages/Contacto.tsx` — move to a `site_settings` table if you need them DB-driven.

---

## 🌍 Deployment

The frontend is a standard **static Vite SPA** — it runs anywhere.

### Vercel
1. Import the GitHub repo
2. Framework preset: **Vite**
3. Build command: `npm run build` · Output dir: `dist`
4. Add the three `VITE_*` env vars
5. Deploy

### Netlify
1. New site from Git
2. Build: `npm run build` · Publish: `dist`
3. Add a `public/_redirects` file with: `/*  /index.html  200` (for SPA routing)
4. Add the three `VITE_*` env vars

### Cloudflare Pages / Render / Static host
Same recipe: build with `npm run build`, serve `dist/`, ensure SPA fallback to `index.html`.

### Supabase (backend)
- Database, Auth, Storage, and Edge Functions all live in your Supabase project — independent of where the frontend is hosted.
- Use the [Supabase CLI](https://supabase.com/docs/guides/cli) for migrations and edge function deploys:
  ```bash
  supabase link --project-ref YOUR_REF
  supabase db push                    # apply migrations
  supabase functions deploy           # deploy all functions
  ```

---

## 💳 Payments

The current build uses **subscription simulation** — `self_change_plan()` switches plans without charging. To wire up real billing:
- **Stripe**: add `@stripe/stripe-js`, create a `stripe-checkout` edge function, swap the `self_change_plan` RPC call in `src/hooks/useSubscription.tsx`.
- **Paddle / PayPal**: same pattern, different SDK.

---

## 📁 Project Structure

```
src/
├── components/        # UI components (Header, Footer, cards, admin/, dashboard/, ui/)
├── pages/             # Route-level pages (admin/, dashboard/, public)
├── hooks/             # useAuth, useSubscription, useMarketContext, ...
├── lib/               # Pure logic: properties, leads, subscriptions, analytics, ...
├── integrations/
│   └── supabase/      # AUTO-GENERATED — do not hand-edit client.ts or types.ts
└── index.css          # Design tokens (HSL)

supabase/
├── functions/         # Edge functions (Deno)
├── migrations/        # SQL migrations (export from Supabase Studio)
└── config.toml
```

---

## ✅ Portability Checklist

- [x] No Lovable-specific runtime dependencies in production code
- [x] Standard Vite + React + Supabase stack
- [x] All secrets via environment variables
- [x] Database schema reproducible via Supabase migrations
- [x] Edge functions are vanilla Deno — deployable via Supabase CLI
- [x] AI calls go through one swappable gateway (`LOVABLE_API_KEY`)
- [x] Configurable content (social, categories, plans) in DB, not code
- [x] Standard SPA — works on any static host

---

## 🛠️ Maintenance Notes

**Do not hand-edit** these auto-generated files:
- `src/integrations/supabase/client.ts`
- `src/integrations/supabase/types.ts` (regenerate with `supabase gen types typescript --linked > src/integrations/supabase/types.ts`)
- `.env` (managed by your host or Supabase CLI)

**Updating types after schema changes**:
```bash
supabase gen types typescript --linked > src/integrations/supabase/types.ts
```

---

## 📜 License

Proprietary — © SOMNIA. Adjust to your preferred license before open-sourcing.
