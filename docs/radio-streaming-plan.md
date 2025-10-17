# Radio Streaming Rollout Plan & Admin Guide

This guide captures the end-to-end rollout strategy for introducing live radio streaming to the tourism platform. It aligns development, product, and operations teams on scope, data model, code organization, deployment practices, and ongoing maintenance.

> **Audience:** Product owners, engineers, DevOps, and content admins responsible for the radio experience.

---

## Table of Contents

- [Implementation Phases](#implementation-phases)
- [Proposed Architecture](#proposed-architecture)
- [Supabase Data Model](#supabase-data-model)
- [Adding or Updating Radio Stations](#adding-or-updating-radio-stations)
- [Sample Implementations](#sample-implementations)
- [Deployment & QA Checklist](#deployment--qa-checklist)
- [SEO & Vercel Deployment Best Practices](#seo--vercel-deployment-best-practices)
- [Environment Variables & Scripts](#environment-variables--scripts)
- [Next Steps & Ownership](#next-steps--ownership)

---

## Implementation Phases

| Phase | Scope | Key Deliverables | Dependencies |
| --- | --- | --- | --- |
| **0. Discovery & Baseline** | Confirm streaming provider, finalize branding, inventory existing assets. | Provider SLA, fallback MP3 streams, asset catalogue. | Supabase project, `public` storage bucket, [lib/supabase/client.ts](../lib/supabase/client.ts). |
| **1. Data Model & API Contracts** | Provision Supabase tables, write seed scripts, expose typed access layer. | `radio_stations`, `radio_station_schedules`, `radio_ad_campaigns` tables; seed SQL (`scripts/04-create-radio-stations.sql`). | Supabase SQL editor or CLI, RLS policies, [lib/supabase/server.ts](../lib/supabase/server.ts). |
| **2. UI & Player Foundation** | Build radio listing & station detail views, hook up stream player, provide responsive layout. | `app/(marketing)/radio/page.tsx`, `app/(marketing)/radio/[slug]/page.tsx`, components in `components/radio/*`. | Phase 1 data access helpers, Shadcn UI primitives, Tailwind utilities. |
| **3. Monetisation & Analytics** | Configure ad slots, rotation rules, and telemetry. | `RadioAdSlot`, integration with Supabase ad impressions table; dashboard widgets in `app/admin/dashboard/page.tsx`. | Supabase row inserts, Plausible/Vercel Analytics, marketing assets. |
| **4. Launch Hardening** | QA, SEO, deployment checks, incident playbooks. | Caching policy, health checks, admin SOPs, runbook excerpt. | Vercel envs, `next.config.mjs`, observability tooling. |

> **Go/No-Go gates:** Each phase promotes after Supabase migrations are applied and `pnpm build` succeeds on Vercel preview.

---

## Proposed Architecture

```
app/
└─ (marketing)/
   └─ radio/
      ├─ page.tsx                    # Station directory (SSG with ISR)
      ├─ layout.tsx                  # Shared hero, metadata, breadcrumb
      ├─ [slug]/
      │  └─ page.tsx                # Station detail, player + schedule
      └─ loading.tsx                 # Skeletons for streaming route
components/
└─ radio/
   ├─ radio-station-card.tsx        # Grid cards for directory
   ├─ radio-station-list.tsx        # Suspense-aware station list
   ├─ radio-stream-player.tsx       # HLS/audio player with fallback
   ├─ radio-schedule.tsx            # Daily / weekly programming view
   └─ radio-ad-slot.tsx             # Contextual ad rendering wrapper
lib/
└─ radio/
   ├─ types.ts                      # Shared TS interfaces for radio entities
   ├─ stations.ts                   # Supabase queries + caching helpers
   ├─ schedules.ts                  # Schedule queries + transformation
   ├─ ads.ts                        # Ad inventory fetch & targeting helpers
   └─ static-data.ts                # Optional build-time fallback data
```

- UI files follow the pattern already used in `app/rentals/page.tsx` and `app/blog/[slug]/page.tsx` for metadata and Suspense boundaries.
- Reusable presentation components live in `components/radio/*` to stay consistent with existing vertical slices such as `components/rental-grid.tsx`.
- Domain logic and storage concerns stay under `lib/radio/*`, mirroring `lib/actions.ts` and Supabase helpers.

---

## Supabase Data Model

Create schema additions via a new migration script (`scripts/04-create-radio-stations.sql`). Example DDL:

```sql
-- scripts/04-create-radio-stations.sql
create table if not exists public.radio_stations (
  id uuid primary key default gen_random_uuid(),
  slug text unique not null,
  name text not null,
  stream_url text not null,
  fallback_stream_url text,
  description text,
  city text,
  language text,
  logo_url text,
  is_featured boolean default false,
  genres text[] default '{}',
  bitrate_kbps integer,
  created_at timestamptz default timezone('utc', now()),
  updated_at timestamptz default timezone('utc', now())
);

create table if not exists public.radio_station_schedules (
  id uuid primary key default gen_random_uuid(),
  station_id uuid references public.radio_stations(id) on delete cascade,
  day_of_week smallint check (day_of_week between 0 and 6),
  start_time time not null,
  end_time time not null,
  title text not null,
  host text,
  description text,
  created_at timestamptz default timezone('utc', now())
);

create table if not exists public.radio_ad_campaigns (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  advertiser text not null,
  media_url text not null,
  click_url text,
  start_at timestamptz not null,
  end_at timestamptz not null,
  targeting jsonb default '{}'::jsonb,
  created_at timestamptz default timezone('utc', now())
);

create table if not exists public.radio_ad_slots (
  id uuid primary key default gen_random_uuid(),
  station_id uuid references public.radio_stations(id) on delete cascade,
  campaign_id uuid references public.radio_ad_campaigns(id) on delete set null,
  slot_position text check (slot_position in ('pre-roll','mid-roll','sidebar','banner')),
  weight integer default 1,
  created_at timestamptz default timezone('utc', now())
);

alter table public.radio_stations
  enable row level security;

create policy "Public read radio stations" on public.radio_stations
  for select
  using (true);

comment on table public.radio_stations is 'Metadata for live radio stations exposed in the marketing site.';
```

**Additional recommendations**

1. Seed a minimal catalogue in `scripts/05-seed-radio-stations.sql` to mirror how `scripts/02-seed-sample-data.sql` bootstraps rentals.
2. Store station logos and host imagery in the existing Supabase **public** bucket for CDN delivery.
3. Expose typed helpers in `lib/radio/stations.ts` using the exported `Database` types from [lib/supabase/client.ts](../lib/supabase/client.ts).
4. Surface metrics in `app/admin/dashboard/page.tsx` by querying `radio_ad_slots` and `radio_station_schedules` once RLS allows authenticated admin roles.

---

## Adding or Updating Radio Stations

1. **Insert metadata in Supabase**
   - Use the SQL script (`scripts/05-seed-radio-stations.sql`) or Supabase dashboard to add rows to `public.radio_stations`.
   - For quick changes, `psql < scripts/05-seed-radio-stations.sql` keeps environments consistent (dev/staging/prod).
2. **Upload creative assets**
   - Place logos and cover art into the `public/radio/` folder within the Supabase storage bucket.
   - Reference the public URL in the `logo_url` column.
3. **Define programming schedule**
   - Add entries to `public.radio_station_schedules` for weekly shows.
   - Use a helper like `upsertStationSchedule` inside `lib/radio/schedules.ts` for batch updates.
4. **Configure ad slots**
   - Link campaigns to stations within `public.radio_ad_slots` to drive the `RadioAdSlot` component.
   - Campaign media should be transcoded to HLS/MP3 compatible with the player.
5. **Wire into the application**
   - Ensure `getStations` in `lib/radio/stations.ts` returns the new station (with caching via `unstable_cache`).
   - Update any fallback data in `lib/radio/static-data.ts` so previews continue to work offline.
6. **Invalidate caches**
   - Trigger `revalidatePath('/radio')` from an admin action or redeploy to surface the new station.

> Admins can manage the catalogue through a future `app/admin/radio` route once CRUD UI is prioritized.

---

## Sample Implementations

### Directory Page

```tsx
// app/(marketing)/radio/page.tsx
import { unstable_cache } from "next/cache"
import { RadioStationList } from "@/components/radio/radio-station-list"
import { getStations } from "@/lib/radio/stations"

export const revalidate = 300 // 5 minutes ISR

export const metadata = {
  title: "Sri Lanka Radio Directory | Ceylon Travels",
  description: "Stream curated Sri Lankan radio stations with live schedules, hosts, and genres.",
}

const getCachedStations = unstable_cache(() => getStations(), ["radio-stations"], { revalidate })

export default async function RadioDirectoryPage() {
  const stations = await getCachedStations()
  return (
    <main className="bg-gray-50 min-h-screen">
      <section className="py-20">
        <div className="max-w-6xl mx-auto px-6">
          <h1 className="text-4xl font-serif mb-6">Live Radio in Sri Lanka</h1>
          <p className="text-muted-foreground max-w-2xl">
            Discover new music, cultural programming, and travel updates from trusted broadcasters.
          </p>
          <RadioStationList stations={stations} />
        </div>
      </section>
    </main>
  )
}
```

### Station Detail Page

```tsx
// app/(marketing)/radio/[slug]/page.tsx
import { notFound } from "next/navigation"
import { getStationBySlug } from "@/lib/radio/stations"
import { RadioStreamPlayer } from "@/components/radio/radio-stream-player"
import { RadioSchedule } from "@/components/radio/radio-schedule"
import { RadioAdSlot } from "@/components/radio/radio-ad-slot"

export async function generateMetadata({ params }) {
  const station = await getStationBySlug(params.slug)
  if (!station) return { title: "Station not found" }
  return {
    title: `${station.name} | Ceylon Travels Radio`,
    description: station.description,
    alternates: { canonical: `/radio/${station.slug}` },
    openGraph: {
      title: station.name,
      description: station.description,
      images: [{ url: station.logo_url, width: 800, height: 600 }],
    },
  }
}

export default async function RadioStationPage({ params }) {
  const station = await getStationBySlug(params.slug)
  if (!station) notFound()
  return (
    <div className="grid lg:grid-cols-[2fr_1fr] gap-10 max-w-6xl mx-auto py-16 px-6">
      <section className="space-y-8">
        <RadioStreamPlayer station={station} />
        <RadioSchedule stationId={station.id} />
      </section>
      <aside className="space-y-6">
        <RadioAdSlot stationId={station.id} position="sidebar" />
      </aside>
    </div>
  )
}
```

### Ad Placement Component

```tsx
// components/radio/radio-ad-slot.tsx
import Image from "next/image"
import { getActiveAdForSlot } from "@/lib/radio/ads"

interface RadioAdSlotProps {
  stationId: string
  position: "pre-roll" | "mid-roll" | "sidebar" | "banner"
}

export async function RadioAdSlot({ stationId, position }: RadioAdSlotProps) {
  const ad = await getActiveAdForSlot({ stationId, position })
  if (!ad) return null

  return (
    <a
      href={ad.click_url ?? "#"}
      target="_blank"
      rel="noopener noreferrer"
      className="block rounded-xl border bg-white shadow-sm hover:shadow-md transition"
    >
      <Image src={ad.media_url} alt={ad.name} width={640} height={360} className="w-full h-auto rounded-t-xl" />
      <div className="px-4 py-3">
        <p className="text-sm text-muted-foreground">Sponsored</p>
        <h4 className="text-lg font-semibold">{ad.name}</h4>
      </div>
    </a>
  )
}
```

- `getActiveAdForSlot` should implement time-window filtering (based on `start_at` / `end_at`) and weight-based rotation.
- Ad impressions can be captured with a server action that writes to a future `public.radio_ad_impressions` table for reporting in `app/admin/dashboard/page.tsx`.

---

## Deployment & QA Checklist

1. **Schema migrations** – Apply `scripts/04-create-radio-stations.sql` and seed data before promoting to production.
2. **Stream validation** – Confirm each `stream_url` responds with HTTP 200 and is resilient to HEAD requests (Vercel health checks).
3. **Responsive audit** – Test player on mobile breakpoints (360px, 768px) to ensure controls remain accessible.
4. **Accessibility** – Provide captions/ARIA labels for play/pause, volume, and ensure focus states meet WCAG AA similar to `components/navigation.tsx` patterns.
5. **Observability** – Enable Vercel Analytics and log errors through Sentry or 3rd party before launch.
6. **Automated checks** – Run `pnpm lint` and `pnpm build` locally; CI will rerun during PR review.
7. **Smoke tests** – Validate the `/radio` directory, station detail pages, and admin dashboards on the preview deployment.

---

## SEO & Vercel Deployment Best Practices

### Caching & Revalidation

- Use ISR via `export const revalidate = 300` on directory pages. Station pages can rely on `generateStaticParams` with fallback to on-demand revalidation when new stations are added.
- Wrap Supabase fetches in `unstable_cache` to prevent redundant SSR queries.
- For streaming endpoints, keep fetches client-side (player uses HTML5 audio) to avoid caching live content.

### Headers & Edge Behaviour

- Extend `next.config.mjs` with custom headers:
  ```js
  export default {
    headers: async () => [
      {
        source: "/radio/:path*",
        headers: [
          { key: "Cache-Control", value: "public, max-age=60, stale-while-revalidate=300" },
          { key: "X-Content-Type-Options", value: "nosniff" }
        ],
      },
    ],
  }
  ```
- Consider enabling the Edge runtime (`export const runtime = "edge"`) for the radio listing page if response times need to be minimized.

### Environment Configuration

- Set env vars in Vercel project settings (`Production`, `Preview`, `Development`) to avoid leaking secrets into client bundles.
- Use `VERCEL_URL` to compose absolute URLs for OpenGraph metadata (see `app/blog/[slug]/page.tsx` for reference patterns).

### Sitemap & Robots

- Extend `app/sitemap.ts` to include radio routes:
  ```ts
  // app/sitemap.ts
  export default function sitemap() {
    return [
      { url: `${process.env.NEXT_PUBLIC_SITE_URL}/radio`, changefreq: "daily", priority: 0.9 },
      ...stations.map((station) => ({
        url: `${process.env.NEXT_PUBLIC_SITE_URL}/radio/${station.slug}`,
        changefreq: "hourly",
        priority: 0.8,
      })),
    ]
  }
  ```
- Ensure `app/robots.ts` allows crawling for `/radio` while blocking admin dashboards.
- Incorporate structured data (`JSON-LD`) similar to `app/blog/[slug]/page.tsx` for improved SERP visibility.

---

## Environment Variables & Scripts

| Key | Purpose | Scope | Notes |
| --- | --- | --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL | Client + Server | Already consumed in [lib/supabase/client.ts](../lib/supabase/client.ts). |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anon key | Client | Required for unauthenticated queries and the radio listing. |
| `SUPABASE_SERVICE_ROLE_KEY` | Elevated Supabase key | Server only | Needed for scheduled jobs generating ad metrics. Configure as an Edge Config secret. |
| `NEXT_PUBLIC_SITE_URL` | Canonical site URL | Client + Server | Used for sitemap, OpenGraph, and `robots.txt`. |
| `RADIO_STREAM_PROXY_URL` | Optional streaming proxy | Server | Point player to a Vercel Edge Function if streams require HTTPS proxying. |
| `RADIO_DEFAULT_ARTWORK_URL` | Fallback imagery | Client | Use for stations missing logos. |
| `VERCEL_ANALYTICS_ID` | Analytics instrumentation | Client | Enables per-page insights including `/radio`. |
| `SENTRY_DSN` | Error aggregation | Server | Optional but recommended for stream failure monitoring. |

**Scripts**

- `pnpm dev` – local development server.
- `pnpm build` – production build validation before merging.
- `pnpm lint` – ESLint/Tailwind checks; run before PR submission.
- `psql < scripts/04-create-radio-stations.sql` – applies radio schema changes.
- `psql < scripts/05-seed-radio-stations.sql` – seeds sample stations (create the file alongside existing SQL scripts).

---

## Next Steps & Ownership

| Area | Owner | Notes |
| --- | --- | --- |
| Supabase schema & policies | Backend team | Ensure RLS allows anonymous read but restricts writes to admin service role. |
| UI implementation | Frontend team | Follow component structure outlined above; reuse Tailwind tokens from `app/rentals/page.tsx`. |
| Content & scheduling | Content admins | Maintain station catalogue via Supabase dashboard until admin CRUD UI ships. |
| Ad operations | Marketing | Configure campaigns in Supabase and validate creatives before publishing. |
| Monitoring | DevOps | Set up health checks and alerting for stream uptime; coordinate with hosting provider. |

Maintain this document as the source of truth for future enhancements (podcasts, multi-language subtitles, analytics dashboards). Update links and scripts as components graduate from plan to production.
