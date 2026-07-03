# Skirmix

A free esports tracker for **Valorant**, **PUBG**, and **DOTA2** live at **[skirmix.xyz](https://skirmix.xyz)**.

Live and upcoming match tracking, results, searchable team and player profiles (rosters, achievements, stats), aggregated pro-scene news, and original + AI-assisted articles. Mobile-first, built for fans checking scores on their phones and falling down profile rabbit holes.

---

## Why it's interesting (engineering)

Skirmix is a solo, zero-budget project, so most of the work is about squeezing reliable data out of unreliable, rate-limited free sources and keeping it fast and cheap.

- **Swappable data-source adapters.** Every external source lives behind its own adapter in `lib/sources/` returning normalized types: [vlr.gg](https://vlr.gg) community APIs (Valorant), the official PUBG API, Liquipedia, OpenDota (Dota 2), and RSS feeds for news. Community APIs break and get replaced without touching the rest of the app.
- **Cache-or-die.** The PUBG API allows 10 requests/minute and everything else is a free tier, so every external call is cached (ISR / server-side) and **no external API is ever called from the browser** (keys stay server-only). This is the difference between the site working and getting rate-limited into failure.
- **Postgres-backed articles via Supabase.** Original articles are stored in Supabase (Postgres), accessed through PostgREST with plain server-side `fetch` so Next's data cache stays in control. The table is RLS-locked with no policies, reachable only with the service-role key from the server, so DB access can never leak to the client. DB articles publish instantly via cache revalidation, no redeploy. Static articles live as MDX files and the two are merged transparently.
- **AI-assisted drafting.** A daily scheduled job generates article drafts (Anthropic SDK) for editorial review, so the news/articles pipeline is never starting from a blank page.
- **A genuinely hidden admin.** The `/admin` CMS is served only on a secret hostname (config via `ADMIN_HOST`); on any other host `/admin*` returns a plain 404 with no redirect and no breadcrumb that an admin panel even exists. Renaming it is a DNS + env-var change, not a code change.
- **Rate limiting, SEO, and monetization** are first-class: an internal rate limiter, JSON-LD structured data, an RSS feed, and affiliate/gear links.

## Design

"Editorial dark with broadcast moments." The reading layer (news, articles, profiles) is a calm, near-black magazine in dark mode. The live layer is the signature: live match cards break the calm with angled edges, a pulsing LIVE indicator, and the accent color at full strength, reserved exclusively for what is happening right now. The contrast is the brand.

## Stack

- **Next.js 15** (App Router) + **React 19** + **TypeScript**
- **Tailwind CSS v4**
- **Supabase (Postgres)** via PostgREST for DB-backed articles
- **MDX** (`next-mdx-remote` + `gray-matter`) for static articles
- **Anthropic SDK** for AI-assisted drafting
- `rss-parser` for news aggregation

## Deployment

Self-hosted on a **Hetzner VPS** via **Coolify** (containerized), behind **Cloudflare** (DNS, SSL, WAF). Runs alongside another production app on the same box. The daily draft job runs as a scheduled request to an internal cron route.

## Data attribution

Tournament, roster, and achievement data from **Liquipedia** is used under its CC license with visible attribution wherever it appears. Match data via community vlr.gg APIs; PUBG stats via the official PUBG API.

## Structure

```
app/            Routes: matches (home), news, articles, teams, players, results, admin
lib/sources/    One adapter per external data source (normalized, swappable)
lib/            Data logic, DB articles, draft generator, rate limiting, SEO helpers
content/        MDX articles
```

Nav: **Matches · News · Articles · Teams & Players**, with persistent instant search.
