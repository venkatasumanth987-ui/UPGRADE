# UPGRADE | Student events and registration

UPGRADE helps students find events, compare dates and look for teammates by skill. TECHLURA’s public demo uses sample listings. Check the organizer’s page for current dates, eligibility and registration.

[![Open the demo](https://img.shields.io/badge/Open_the_demo-26354F?style=for-the-badge&logo=netlify&logoColor=white)](https://6b1b8aa7d7610c159d5dcf65--upgrade-event-upgrade-events.netlify.app/)
[![Explore events](https://img.shields.io/badge/Explore_events-57418B?style=for-the-badge&logo=netlify&logoColor=white)](https://6b1b8aa7d7610c159d5dcf65--upgrade-event-upgrade-events.netlify.app/explore)
[![View calendar](https://img.shields.io/badge/View_calendar-1565A7?style=for-the-badge&logo=netlify&logoColor=white)](https://6b1b8aa7d7610c159d5dcf65--upgrade-event-upgrade-events.netlify.app/calendar)

[![UPGRADE event discovery page with sample opportunities](https://github.com/user-attachments/assets/ffb0c90e-28c6-4026-bae6-6dac031c9be0)](https://6b1b8aa7d7610c159d5dcf65--upgrade-event-upgrade-events.netlify.app/)

## Find an event that fits

**Start with a skill or interest.** Search for a topic such as AI, then narrow the results to hackathons or workshops. Each event card shows the organizer, date and format.

[![Explore page with category filters and student event cards](https://github.com/user-attachments/assets/e92dfc6b-6bb0-47f3-b887-9decfb7b0c6a)](https://6b1b8aa7d7610c159d5dcf65--upgrade-event-upgrade-events.netlify.app/explore)

**Check the date.** Select a day on the calendar to see its events. Use the domain filter to narrow the list before opening an event.

[![UPGRADE calendar showing a selected day and event details](https://github.com/user-attachments/assets/719f7118-9cfc-46be-a3e6-ae9a459c3022)](https://6b1b8aa7d7610c159d5dcf65--upgrade-event-upgrade-events.netlify.app/calendar)

## From discovery to registration

```mermaid
flowchart LR
    A[Search events] --> B[Check dates and eligibility]
    B --> C{Need teammates?}
    C -->|Yes| D[Find skills in Team Up]
    D --> E[Open organizer registration]
    C -->|No| E
```

Saving an event helps you track it. The organizer handles registration and confirms your place.

## Developer setup

Use Node.js 24, pnpm and a Bash-compatible shell. The [React frontend](./artifacts/upgrade-events), [API server](./artifacts/api-server) and [database package](./lib/db) share a TypeScript workspace.

```sh
git clone https://github.com/venkatasumanth987-ui/UPGRADE.git
cd UPGRADE
pnpm install --frozen-lockfile
pnpm run typecheck
```

For database-backed development, set `DATABASE_URL` to a development PostgreSQL instance. Keep credentials outside the repository. Run the API and frontend in separate terminals after configuring their environments.

```sh
pnpm --filter @workspace/api-server run dev
pnpm --filter @workspace/upgrade-events run dev
```

[Detailed design and roadmap](https://github.com/venkatasumanth987-ui/UPGRADE/blob/dc31d97dca1bc5f1b1ff400027b10c5e707b9f35/README.md) · [MIT license](./LICENSE)
