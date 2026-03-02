<wizard-report>
# PostHog post-wizard report

The wizard has completed a deep integration of PostHog analytics into your **DevEvent** Next.js App Router application. Here is a summary of everything that was set up:

## Changes made

- **`instrumentation-client.ts`** (new) — Initializes PostHog on the client side using the Next.js 15.3+ `instrumentation-client` pattern. Configured with a reverse proxy ingestion path (`/ingest`), error tracking (`capture_exceptions: true`), the `2026-01-30` defaults, and debug mode in development.
- **`next.config.ts`** (updated) — Added PostHog reverse proxy rewrites (`/ingest/*` → `https://us.i.posthog.com/*` and `/ingest/static/*` → `https://us-assets.i.posthog.com/static/*`) plus `skipTrailingSlashRedirect: true` to prevent dropped events.
- **`.env.local`** (new) — `NEXT_PUBLIC_POSTHOG_KEY` and `NEXT_PUBLIC_POSTHOG_HOST` added and covered by `.gitignore`.
- **`components/ExploreBtn.tsx`** (updated) — Converted to use PostHog; fires `explore_events_clicked` when the hero CTA button is clicked.
- **`components/EventCard.tsx`** (updated) — Made a client component; fires `event_card_clicked` with `event_title`, `event_slug`, `event_location`, and `event_date` properties when a user clicks any event card.
- **`components/Navbar.tsx`** (updated) — Made a client component; fires `nav_link_clicked` with a `nav_label` property (e.g. `"Home"`, `"Events"`, `"Create Events"`, `"Logo"`) on every navigation click.

## Events instrumented

| Event name | Description | File |
|---|---|---|
| `explore_events_clicked` | User clicked the "Explore Events" hero CTA button, signalling intent to browse events | `components/ExploreBtn.tsx` |
| `event_card_clicked` | User clicked an individual event card; captures title, slug, location, and date | `components/EventCard.tsx` |
| `nav_link_clicked` | User clicked a navbar link; captures the label of the link clicked | `components/Navbar.tsx` |

## Next steps

We've built some insights and a dashboard for you to keep an eye on user behavior, based on the events we just instrumented:

- **Dashboard — Analytics basics:** https://us.posthog.com/project/322473/dashboard/1307489
- **Explore Events Clicks & Event Card Clicks (Daily):** https://us.posthog.com/project/322473/insights/mPnCSTUg
- **Homepage-to-Event Exploration Funnel:** https://us.posthog.com/project/322473/insights/I5HgUy26
- **Top Clicked Events (by Title):** https://us.posthog.com/project/322473/insights/Vbr5rHXX
- **Nav Link Click Distribution:** https://us.posthog.com/project/322473/insights/Df1SD5aM
- **Daily Active Users (Unique):** https://us.posthog.com/project/322473/insights/aWvukcDf

### Agent skill

We've left an agent skill folder in your project. You can use this context for further agent development when using Claude Code. This will help ensure the model provides the most up-to-date approaches for integrating PostHog.

</wizard-report>
