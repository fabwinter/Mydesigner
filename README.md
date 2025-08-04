# MyDesigns Clone – Sprint 1 Foundation

This starter repo delivers **Sprint 1** from the roadmap:

1. **Next.js 14 + TypeScript** with the App Router
2. **Tailwind CSS** using design tokens exposed as CSS variables
3. **Light / Dark theme toggle** via `next-themes`
4. **CI pipeline** (GitHub Actions) + ESLint + Prettier

## Getting started

```bash
pnpm install  # or npm install / yarn install
pnpm dev      # starts http://localhost:3000
```

## Scripts

| Script | Purpose |
|--------|---------|
| `dev` | local development |
| `build` | production build |
| `start` | run the built app |
| `lint` | ESLint health check |

## Design tokens

We expose HSL values via CSS variables:

```css
:root {
  --color-primary: 222 47% 11%;
  --color-secondary: 210 38% 91%;
  --color-accent: 199 84% 55%;
}
```

Tailwind uses these through the `hsl(var(--color-name) / <alpha-value>)` pattern so you can
call `text-primary` or `bg-accent/80` straight in JSX.

## Theme toggle

See `src/components/ThemeToggle.tsx` for a minimal implementation.  
If you want fancy icons, swap in Heroicons or Lucide.

## CI

The GitHub workflow lints and builds the app on every push & pull request. Extend this
to run type checks (`pnpm tsc --noEmit`) or Cypress once those are in place.


---

## Sprint 2 – Core SaaS

### Added
1. **Supabase integration** – user auth + usage table access (see `src/lib/*`).
2. **NextAuth** with Supabase adapter & GitHub provider – API route at `/api/auth/[...nextauth]`.
3. **Protected dashboard** with middleware, showing a live **usage meter** component.
4. **Storybook** setup (`npm run storybook`) with sample stories.
5. **Accessibility fixes** – skip‑link, landmark IDs, improved labels.

### Setup notes

```bash
# copy .env.example → .env.local
cp .env.example .env.local
# then fill in:
#  - Supabase URL + keys
#  - NEXTAUTH_SECRET   (openssl rand -base64 32)
#  - GitHub OAuth creds if you enable that provider
```

> **Database schema**  
> Run the SQL in `/supabase/usage_table.sql` to create the `usage` table.

```sql
create table if not exists public.usage (
  user_id uuid primary key references auth.users(id) on delete cascade,
  used    integer not null default 0,
  quota   integer not null default 1000
);
```

### Storybook

```bash
npm run storybook   # localhost:6006
```

---



---

## Sprint 3 – Batch Engine & Canvas

### Added
1. **BullMQ queue** (`src/lib/queue.ts`) + **Node worker** (`workers/imageProcessor.ts`) using **Sharp** for image resizing.  
   *Start with:* `npm run worker`
2. **/api/queue/process-image** – enqueue jobs from the app (protected by auth).
3. **Fabric.js Editor MVP** – `/editor` route with live canvas editing.
4. **Stripe integration** – `/api/stripe/create-checkout-session` and webhook handler. Upgrade button on dashboard.
5. **Env additions** – Redis & Stripe keys in `.env.example`.
6. `npm run dev:all` – run Next.js + worker concurrently.

> **Note**: Worker relies on Supabase Storage bucket named `images` and the `usage` table to exist.

### Local queue testing

```bash
docker run -p 6379:6379 redis/redis-stack-server:latest    # Redis
npm run worker                                              # start worker
```

### Stripe webhook

Remember to forward webhooks in dev:

```bash
stripe listen --forward-to localhost:3000/api/stripe/webhook
```

---



---

## Sprint 4 – Marketplace & AI

### Added
1. **AI image generation** via OpenAI DALL·E → `/api/ai/generate` & `<AIGenerator />` on the dashboard.  
   • Consumes 1 credit per generation.  
2. **Marketplace OAuth connectors**  
   • Etsy (`/api/etsy/auth`, `/api/etsy/callback`)  
   • Shopify (`/api/shopify/auth?shop=yourshop.myshopify.com`, `/api/shopify/callback`)  
   • Tokens stored in new `integrations` table (`supabase/integrations_table.sql`).  
3. **PostHog analytics** – lightweight snippet injected when `NEXT_PUBLIC_POSTHOG_KEY` is set.  
4. **PWA support** – `next-pwa`, manifest, icons, offline caching.  
5. **Env** – OpenAI, Etsy, Shopify, PostHog keys added to `.env.example`.

### Usage

```bash
npm run dev:all          # Next.js, worker, PWA in dev
```

**AI generator** – Go to Dashboard → AI Image Generator, enter a prompt, credits drop accordingly.

**Etsy / Shopify** – Hit auth endpoints, approve, tokens saved (no UI yet). You can now build bulk‑listing tasks in later sprints.

---



---

## Sprint 5 – Optimisation & Expansion

### Added
1. **Internationalisation**  
   • `next-i18next` with **English (en)** & **Spanish (es)** locales  
   • `LocaleSwitcher` floating toggle (top‑right).  
2. **GDPR / Cookie consent banner** – minimal banner saved to `localStorage`.  
3. **Micro‑interactions** – Framer Motion button scaling on AI generator.  
4. **PWA polish** – manifest already, now i18n ready paths.  
5. **Performance sweep** – minor code‑splits & next/image placeholders (ongoing).  

### How to use i18n

- Default locale: **/en** (or no prefix).  
- Switch locale via top‑right buttons or direct URLs, e.g. `/es/dashboard`.

### Lighthouse

Run:

```bash
npx lighthouse http://localhost:3000 --preset best-practices --view
```

Target scores: **Performance ≥ 90**, **Accessibility ≥ 90**, **SEO ≥ 90**.

---

