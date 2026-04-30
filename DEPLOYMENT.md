# Deployment Guide

Step-by-step guide for deploying SOMNIA outside Lovable.

## 1. Export the code
- Connect GitHub via Lovable (Connectors → GitHub) and clone the repo, **or** download the project ZIP.
- `cd` into the project and run `npm install`.

## 2. Provision Supabase
1. Create a new project at [supabase.com](https://supabase.com).
2. Copy **Project URL**, **anon key**, and **project ref** into `.env`:
   ```env
   VITE_SUPABASE_URL=...
   VITE_SUPABASE_PUBLISHABLE_KEY=...
   VITE_SUPABASE_PROJECT_ID=...
   ```
3. Install Supabase CLI: `npm i -g supabase`
4. Link & push the schema:
   ```bash
   supabase login
   supabase link --project-ref YOUR_REF
   supabase db push
   ```
5. Create the storage buckets:
   - `property-images` (public)
   - `lead-reports` (private)
6. Deploy edge functions:
   ```bash
   supabase functions deploy ai-assistant
   supabase functions deploy ai-generate-description
   supabase functions deploy ai-search-parser
   supabase functions deploy lead-intelligence-report
   supabase functions deploy market-insights
   ```
7. Set edge function secrets in Supabase Dashboard → Edge Functions → Secrets:
   - `LOVABLE_API_KEY` (or your own AI provider key — see step 4 below)

## 3. Bootstrap admin user
1. Sign up through the app at `/auth`.
2. In Supabase SQL Editor:
   ```sql
   SELECT public.promote_first_admin();
   ```
3. Sign out and back in. You should now see `/admin`.

## 4. (Optional) Replace the AI provider
Each function in `supabase/functions/` calls `https://ai.gateway.lovable.dev`. To migrate:
- Pick a provider: OpenAI, Anthropic, Google AI Studio.
- Replace the fetch URL and `Authorization: Bearer ${LOVABLE_API_KEY}` header with the equivalent for your provider.
- Set the new secret (e.g. `OPENAI_API_KEY`) and redeploy.

## 5. Deploy the frontend

### Vercel
```
Framework: Vite
Build:     npm run build
Output:    dist
Env vars:  VITE_SUPABASE_URL, VITE_SUPABASE_PUBLISHABLE_KEY, VITE_SUPABASE_PROJECT_ID
```

### Netlify
Same as Vercel, plus add `public/_redirects`:
```
/*  /index.html  200
```

### Self-hosted (Nginx)
```
location / {
  try_files $uri $uri/ /index.html;
}
```

## 6. Post-deploy smoke tests
- [ ] `/` loads
- [ ] Sign up + email confirmation works
- [ ] Admin can reach `/admin`
- [ ] Property creation respects plan limits
- [ ] AI assistant widget responds
- [ ] Footer social links render from DB

## 7. Ongoing maintenance
- Schema changes → write a migration in `supabase/migrations/`, run `supabase db push`, regenerate types.
- Edge function changes → `supabase functions deploy <name>`.
- Frontend changes → push to Git, Vercel/Netlify auto-deploys.
