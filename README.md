# Sound Snackboard

A playful “audio bento box” where users assemble short sound clips (tap-to-play pads) into looping mini soundscapes, with each pad showing a simple visual meter and a label. Users can create multiple boards, set loop length, adjust per-pad volume/mute/solo, and save/share boards via a compact JSON export/import string (plus localStorage persistence). The UI is split into clear components: Board List, Pad Grid, Transport Controls (play/stop/tempo/loop), Pad Editor (label/color/volume), and Export/Import modal.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
