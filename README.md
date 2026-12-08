# Road to Avengers: Doomsday — Indonesia Countdown

An unofficial fan-made, English-language live countdown to the Indonesian cinema release of **Avengers: Doomsday** on **Wednesday, 16 December 2026**.

## Features

- Live days / hours / minutes / seconds countdown with animated digits
- Switch between Indonesian time zones (WIB, WITA, WIT)
- Progress bar from the 2024 Comic-Con reveal to release day
- "Add to Calendar" (.ics) and share buttons
- "Road to Doomsday" timeline of the films leading up to it
- Dark Doomsday theme: metallic Avengers-style emblem, doom-green glow, drifting ember particles
- Switches to a "Now Showing" state once the release time passes

## Tech

TanStack Start (React 19), Tailwind CSS 4, TypeScript, deployed on Netlify.

## Run locally

```bash
pnpm install
netlify dev   # or: pnpm dev
```

Release date, time zones and timeline content are in `src/components/doomsday/data.ts`.
