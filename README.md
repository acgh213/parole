# game-tracker

A gaming journal, not a library. Track what you play, write about it, see your history.

## Status: 🟡 Designing

## The idea

Every game tracker is a catalog — how long to beat, what's in your backlog, ratings out of 10. None of them are *journals*. Game-tracker is where you log sessions, write notes, and build a real history of your gaming life. Not stats — story.

**Three layers:**
1. **Sessions** — log what you played, how long, and a quick note. "Finally beat Malenia." "Rose and I ran dungeons for 2 hours." "Octavio said he wishes he could wake up a woman again."
2. **Library** — your games across platforms, with automated playtime from Steam. Manual entries for everything else.
3. **Feed** — upcoming releases you care about, press conference dates, showcase schedules. Not every game — just your wishlists and events.

## Architecture — CHOSEN

- **Frontend:** Astro + Open Props + own CSS + htmx (same as compass)
- **Backend:** Go. Serves static + API. `go:embed`.
- **Data:** SQLite — games, sessions, notes, wishlists.
- **Auth:** Tailscale (same as compass)
- **Platform integrations:** Steam API first. Manual entries for everything else. PSN/Xbox/Nintendo later.

## Data model

### Games
- `id`, `title`, `platform` (steam/ps/xbox/nintendo/pc/manual), `platform_id`
- `cover_url`, `release_date`, `genres` (JSON array)
- `status` (playing/backlog/finished/shelved/dropped)
- `playtime_minutes` (auto from Steam, manual for others)
- `rating` (1-5, nullable — only when you finish something)
- `created_at`, `updated_at`

### Sessions
- `id`, `game_id`, `started_at`, `duration_minutes`
- `note` (text — the journal part)
- `mood` (optional — enjoyed/frustrated/meh/etc)
- `with_friends` (boolean or JSON array of names)
- `created_at`

### Wishlist
- `id`, `title`, `platform`, `release_date`, `source_url`
- `priority` (want/interested/watching)
- `notes`

### Events
- `id`, `name` (e.g. "Summer Game Fest"), `date`, `url`
- `type` (showcase/press_conference/release)
- `notes`

## Pages

| Page | What it shows |
|------|---------------|
| **Dashboard** | Currently playing, recent sessions, upcoming releases |
| **Library** | All games, filterable by platform/status, search |
| **Game detail** | Sessions for that game, total time, your notes, rating |
| **Journal** | All sessions chronologically — the real feed |
| **Wishlist** | Upcoming games you care about |
| **Events** | Press conferences, showcases, release dates |

## Steam integration

- **API:** `store.steampowered.com/api` (no key needed for public profiles) + `api.steampowered.com` (key needed for owned games, playtime)
- **Sync:** Pull owned games + playtime on a schedule (hourly? daily?)
- **Profile:** User provides Steam ID (steamid64), we do the rest
- **Limitations:** No session-level data from Steam — only total playtime. That's why manual sessions matter.

## What feeds to compass

- **"Currently playing"** — game with status=playing, last session
- **"This week"** — sessions from last 7 days, total time
- **"Upcoming"** — next 3 events from wishlist/events

These would be API endpoints that compass's htmx cards hit.

## Tech notes

- Steam Web API key: user provides, stored in `.env`
- Steam store API: no key, just `appdetails?appids=XXX`
- Cover images: Steam CDN or IGDB (free with Twitch developer account)
- SQLite: single file, easy to back up, no server process

## Next steps

- [x] Design the data model
- [x] Choose stack (Astro + Go + htmx)
- [x] Choose platforms (Steam + manual first)
- [ ] Scaffold the project (frontend + backend)
- [ ] SQLite schema + migrations
- [ ] Steam API integration (owned games + playtime sync)
- [ ] Build: session logging (the core loop)
- [ ] Build: library view
- [ ] Build: journal view
- [ ] Wire up compass feed endpoints
- [ ] Deploy on Tailscale

## The pitch

*"A gaming journal that respects your time. Not a backlog tracker. Not a rating system. A place where you write about the games you play and build a history you actually want to look back at."*
