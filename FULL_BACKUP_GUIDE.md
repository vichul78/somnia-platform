# SOMNIA — Full Backup & Reconstruction Guide

This document describes everything required to fully reconstruct the SOMNIA real estate platform outside of Lovable, including frontend, backend (Supabase), storage, AI, and deployment.

---

## 1. Project Overview

- **Frontend**: React 18 + Vite 5 + TypeScript 5 + Tailwind CSS v3 + shadcn/ui
- **Backend**: Supabase (Postgres + Auth + Storage + Edge Functions)
- **AI**: Provider-agnostic gateway (Lovable AI / OpenAI / Gemini / Claude)
- **Routing**: React Router v6
- **Hosting**: Any static host (Vercel / Netlify / Cloudflare Pages)

---

## 2. Required Environment Variables (Frontend)

Create a `.env` at the project root:

```env
VITE_SUPABASE_URL="https://YOUR_PROJECT.supabase.co"
VITE_SUPABASE_PUBLISHABLE_KEY="YOUR_ANON_KEY"
VITE_SUPABASE_PROJECT_ID="YOUR_PROJECT_REF"
```

These are public (safe to ship to the browser).

---

## 3. Required Edge Function Secrets (Backend)

Set in Supabase → Edge Functions → Secrets:

| Secret | Required | Purpose |
|---|---|---|
| `LOVABLE_API_KEY` | optional | Lovable AI Gateway (default provider) |
| `OPENAI_API_KEY` | optional | OpenAI provider |
| `GEMINI_API_KEY` | optional | Google Gemini provider |
| `ANTHROPIC_API_KEY` | optional | Anthropic Claude provider |
| `AI_PROVIDER` | optional | `lovable` \| `openai` \| `gemini` \| `claude` |
| `AI_PROVIDER_FALLBACK` | optional | comma-separated fallback chain |
| `N8N_WEBHOOK_URL` | optional | Fallback n8n webhook URL (DB row in `n8n_settings` takes precedence) |
| `N8N_WEBHOOK_SECRET` | optional | Fallback shared secret sent as `X-Somnia-Webhook-Secret` |
| `SUPABASE_URL` | auto | injected by Supabase |
| `SUPABASE_ANON_KEY` | auto | injected by Supabase |
| `SUPABASE_SERVICE_ROLE_KEY` | auto | injected by Supabase |
| `SUPABASE_DB_URL` | auto | injected by Supabase |
| `SUPABASE_JWKS` | auto | injected by Supabase |

At least one AI provider key is required for AI features.
n8n keys are optional — the super-admin UI at `/super-admin/integrations/n8n` configures them at runtime.

---

## 4. Database Schema Overview

All tables live in the `public` schema with **Row-Level Security enabled**.

### Tables

| Table | Purpose |
|---|---|
| `profiles` | User profile data linked to `auth.users` |
| `user_roles` | Role assignments (`admin`, `super_admin`, `agente`, `usuario`) |
| `properties` | Property listings |
| `projects` | New construction / development projects |
| `property_categories` | Configurable property categories |
| `agents` | Real-estate agent directory (with avatar_url) |
| `leads` | Contact form submissions |
| `lead_reports` | Generated lead intelligence reports |
| `favorites` | User-saved properties |
| `subscription_plans` | Plan catalogue (Free / Pro / Elite) |
| `user_subscriptions` | Active subscription per user |
| `payment_methods` | Available payment methods |
| `payment_records` | Payment submissions and proofs |
| `reference_prices` | Market reference pricing per zone |
| `reference_costs` | Standard transaction cost catalogue |
| `social_links` | Configurable footer social URLs |
| `analytics_events` | Frontend analytics events |
| `site_settings` | Dynamic site configuration (e.g. AI provider) |
| `n8n_settings` | n8n integration config (URL, secret, per-event toggles) — super-admin only |
| `webhook_logs` | Audit log of webhook attempts (status, HTTP code, retry attempts) — admin read-only |

### Enums

- `app_role`: `admin`, `super_admin`, `agente`, `usuario`
- `property_status`, `property_type`, `operation`
- `project_status`, `project_type`
- `lead_source`: `contacto`, `publicar`, `propiedad`
- `analytics_event_type`

### Database Functions

- `has_role(user_id, role)` — security-definer role check
- `is_admin(user_id)` / `is_super_admin(user_id)` — privilege checks
- `handle_new_user()` — trigger that creates profile + assigns Free plan on signup
- `can_create_property(user_id)` / `enforce_property_limit()` — plan limit enforcement
- `count_user_properties(user_id)`
- `self_change_plan(plan_id, cycle)` — user-initiated plan switching (free plans only)
- `admin_activate_subscription(user_id, plan_id, cycle)` — admin override
- `assign_lead_owner()` — trigger that assigns lead to property owner
- `promote_first_admin()` — bootstraps the first admin (call once after deploy)
- `set_updated_at()` — generic timestamp trigger

---

## 5. RLS Policy Summary (plain English)

- **profiles**: users see/edit only their own profile; admins see all.
- **user_roles**: users see their own roles; admins/super-admins manage all.
- **properties**: published properties are public; admins and agents see all; agents edit only their own; only admins can delete.
- **projects**: active projects are public; only admins can write.
- **property_categories**: enabled categories are public; only admins write.
- **agents**: active agents are public; only admins write.
- **leads**: anyone can submit a valid lead; admins see all; agents see only leads assigned to their properties.
- **lead_reports**: admin-only.
- **favorites**: user-only (own rows).
- **subscription_plans**: active plans are public; admins/super-admins manage.
- **user_subscriptions**: users see their own; admins/super-admins manage.
- **payment_methods**: enabled methods are public; super-admins manage.
- **payment_records**: users see/create their own; admins review.
- **reference_prices / reference_costs**: public read; admins write.
- **social_links**: enabled links public; admins write.
- **analytics_events**: anyone can insert valid events; admins read.
- **site_settings**: public read; admins/super-admins write.

---

## 6. Storage Buckets

| Bucket | Public | Used for |
|---|---|---|
| `property-images` | ✅ | Property photos |
| `agent-avatars` | ✅ | Agent profile pictures |
| `lead-reports` | ❌ | Generated PDF/CSV reports (admin only) |
| `payment-proofs` | ❌ | Uploaded payment confirmations |

---

## 7. Edge Functions

Located in `supabase/functions/`:

- `ai-router` — unified provider-agnostic AI entry point
- `ai-assistant` — conversational property assistant
- `ai-generate-description` — auto-generate property descriptions
- `ai-search-parser` — natural-language search parsing
- `lead-intelligence-report` — generates lead analytics reports
- `market-insights` — market trend analysis
- `dispatch-webhook` — dispatches platform events to n8n with retry (3 attempts, exponential backoff) and signed `X-Somnia-Webhook-Secret` header

### n8n Integration

Domain events are pushed to n8n via Postgres triggers calling the `dispatch-webhook` edge function:

| DB trigger source | Event sent |
|---|---|
| `INSERT` on `leads` | `new_lead_created` |
| `UPDATE` on `leads` (`contacted` → true) | `lead_verified` |
| `properties.status` → `publicado` | `property_published` |
| `INSERT` on `profiles` | `user_registered` |
| `INSERT` on `payment_records` (pending) | `payment_pending` |
| `payment_records.status` → `approved`/`paid` | `payment_approved` |
| `INSERT`/`UPDATE` on `user_subscriptions` | `subscription_changed` |

Configure URL, secret, and per-event toggles at `/super-admin/integrations/n8n`. Every attempt is logged in `webhook_logs`.

Shared logic in `supabase/functions/_shared/ai/`:
- `provider.ts` — router with fallback
- `openai.ts` / `gemini.ts` / `claude.ts` / `lovable.ts` — adapters
- `guards.ts` — auth, role/plan rate limiting
- `types.ts` — shared types

Deploy with:
```bash
supabase functions deploy <name>
```

---

## 8. Authentication

- Method: Supabase Auth (email + password). Add Google/Apple in Supabase → Authentication → Providers.
- Roles enum (`app_role`): `admin`, `super_admin`, `agente`, `usuario`.
- Bootstrap first admin after sign-up:
  ```sql
  SELECT public.promote_first_admin();
  ```

---

## 9. Reconstruction Steps (from this ZIP)

### 9.1 Install
```bash
unzip somnia-platform-latest.zip
cd somnia-platform-latest
npm install
```

### 9.2 Provision Supabase
1. Create project at [supabase.com](https://supabase.com).
2. Copy URL + anon key + project ref into `.env`.
3. Install CLI: `npm i -g supabase`
4. Link & push schema:
   ```bash
   supabase login
   supabase link --project-ref YOUR_REF
   supabase db push
   ```
5. Create storage buckets: `property-images` (public), `agent-avatars` (public), `lead-reports` (private), `payment-proofs` (private).
6. Deploy edge functions:
   ```bash
   supabase functions deploy ai-router
   supabase functions deploy ai-assistant
   supabase functions deploy ai-generate-description
   supabase functions deploy ai-search-parser
   supabase functions deploy lead-intelligence-report
   supabase functions deploy market-insights
   supabase functions deploy dispatch-webhook
   ```
7. Set required edge-function secrets (see section 3).

### 9.3 Bootstrap admin
1. Sign up via `/auth`.
2. In Supabase SQL editor: `SELECT public.promote_first_admin();`
3. Sign out / in — `/admin` is now accessible.

### 9.4 Run locally
```bash
npm run dev      # http://localhost:8080
npm run build
npm run preview
```

### 9.5 Deploy frontend

**Vercel / Netlify / Cloudflare Pages**
- Framework: Vite
- Build: `npm run build`
- Output: `dist`
- Env vars: the three `VITE_*` keys from section 2
- Netlify needs `public/_redirects` containing `/*  /index.html  200`

---

## 10. Post-Deploy Smoke Tests

- [ ] Homepage loads
- [ ] Sign up + email confirmation works
- [ ] Admin can reach `/admin`
- [ ] Property creation respects plan limits
- [ ] AI assistant responds
- [ ] Agent avatars upload & display
- [ ] Footer social links render from DB

---

## 11. Maintenance

- Schema changes → add a migration in `supabase/migrations/` + `supabase db push`
- Edge function changes → `supabase functions deploy <name>`
- Regenerate types after schema changes:
  ```bash
  supabase gen types typescript --linked > src/integrations/supabase/types.ts
  ```
- Never hand-edit:
  - `src/integrations/supabase/client.ts`
  - `src/integrations/supabase/types.ts`
  - `.env`

---

## 12. License

Proprietary — © SOMNIA. Adjust before open-sourcing.
