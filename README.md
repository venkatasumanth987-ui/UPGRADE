# UPGRADE | Student events and registration

UPGRADE is a TECHLURA student events platform. Students can browse hackathons and workshops, compare dates on a calendar and use Team Up to find people with complementary skills.

[![Open the demo](https://img.shields.io/badge/Open_the_demo-26354F?style=for-the-badge&logo=netlify&logoColor=white)](https://6b1b8aa7d7610c159d5dcf65--upgrade-event-upgrade-events.netlify.app/)
[![Explore events](https://img.shields.io/badge/Explore_events-57418B?style=for-the-badge&logo=netlify&logoColor=white)](https://6b1b8aa7d7610c159d5dcf65--upgrade-event-upgrade-events.netlify.app/explore)
[![View calendar](https://img.shields.io/badge/View_calendar-1565A7?style=for-the-badge&logo=netlify&logoColor=white)](https://6b1b8aa7d7610c159d5dcf65--upgrade-event-upgrade-events.netlify.app/calendar)

[![UPGRADE event discovery page with sample opportunities](https://github.com/user-attachments/assets/ffb0c90e-28c6-4026-bae6-6dac031c9be0)](https://6b1b8aa7d7610c159d5dcf65--upgrade-event-upgrade-events.netlify.app/)

## The problem

An event announcement might appear in a group chat while the registration deadline sits on another page. A student still has to check eligibility, fit the event around classes and find teammates. UPGRADE brings those steps together before the student visits the organizer’s registration page.

## How it works

### 1. Find an event that fits

Start in Explore with an interest such as AI. Filter by event type and compare the organizer, date and format on each card. A workshop may suit a student learning a topic, while a hackathon gives a team a chance to build something with it.

[![Explore page with category filters and student event cards](https://github.com/user-attachments/assets/e92dfc6b-6bb0-47f3-b887-9decfb7b0c6a)](https://6b1b8aa7d7610c159d5dcf65--upgrade-event-upgrade-events.netlify.app/explore)

### 2. Check the calendar and team requirements

Select a day to view its listings and narrow the results by domain. Open an event to review the details. If the event requires a team, use Team Up to look for missing skills. Saving the event helps track it. The organizer confirms registration.

[![UPGRADE calendar showing a selected day and event details](https://github.com/user-attachments/assets/719f7118-9cfc-46be-a3e6-ae9a459c3022)](https://6b1b8aa7d7610c159d5dcf65--upgrade-event-upgrade-events.netlify.app/calendar)

## Languages and tools

| Tool | Role |
| --- | --- |
| TypeScript and React | Implement the student event interface. |
| Node.js and TypeScript | Run the API server. |
| PostgreSQL | Stores data for database-backed development. |
| pnpm | Manages shared packages and workspace scripts. |

## Project structure

```text
UPGRADE/
├── artifacts/
│   ├── upgrade-events/    React frontend
│   └── api-server/        Backend API
├── lib/db/                Database package
├── pnpm-workspace.yaml    Workspace configuration
└── package.json           Shared commands
```

## Run locally

Use Node.js 24, pnpm and a Bash-compatible shell. Install the workspace packages and check the TypeScript projects.

```bash
git clone https://github.com/venkatasumanth987-ui/UPGRADE.git
cd UPGRADE
pnpm install --frozen-lockfile
pnpm run typecheck
```

## Notes and resources

Set `DATABASE_URL` to a development PostgreSQL instance and keep credentials outside the repository. After configuring the services, start these commands in separate terminals.

```bash
pnpm --filter @workspace/api-server run dev
pnpm --filter @workspace/upgrade-events run dev
```

The public demo uses sample listings. Check the organizer’s page for current dates, eligibility and registration.

## About the author

**[B Venkata Sumanth](https://github.com/venkatasumanth987-ui)**

I work on data analytics, machine learning and web applications. I enjoy turning a practical question into a project that others can run, explore and learn from.
