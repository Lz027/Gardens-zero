# Gardens Zero

> A private digital workspace for notes, conversations, planning, and the links that keep a project moving.

Gardens Zero is a responsive personal workspace built around the feeling of a small operating system. It offers two complementary ways to work: a spatial desktop mode for arranging notes, folders, widgets, and links, and a focused chat mode for capturing and revisiting conversations. Users can move between these modes depending on the device, task, or preferred way of thinking.

The desktop experience is designed for larger screens, where notes can live in movable windows and related work can be grouped into **pillars**. The chat experience is optimized for mobile, with a familiar messaging layout that makes Gardens Zero practical on a phone rather than a desktop interface simply compressed into a narrow viewport. On smaller screens, chat mode becomes the natural default while the wider workspace remains available as the responsive layout allows.

The project combines calm visual design with authenticated persistence, giving each signed-in user a private space for thinking, organizing, and returning to unfinished work across desktop and mobile.

## Workspace modes

| Mode | Best for | Experience |
| --- | --- | --- |
| **Desktop mode** | Planning, arranging, and exploring work on a larger screen | A spatial desk with floating notes, desktop folders, widgets, wallpapers, a recycle bin, and an app dock. |
| **Chat mode** | Quick capture, reflection, and mobile use | A focused conversation interface with saved threads, date separators, rename and delete actions, and pillar filing. It is optimized for touch-sized mobile layouts and is the default mode on smaller screens. |

The two modes are part of the same workspace rather than separate products. Notes, conversations, pillars, calendar information, and preferences remain connected through the shared authenticated data model.

## Features

| Workspace area | What is included |
| --- | --- |
| **Notes** | Draggable and resizable note windows, desktop folders, a recycle bin, and contextual placement actions in the spatial desk. |
| **Chat threads** | A mobile-friendly, WhatsApp-style conversation surface with saved threads, date separators, rename and delete actions, and the ability to file a conversation into a pillar. |
| **Pillars** | Personal folders with editable names, descriptions, icons, accent colors, and progress-oriented entries. Starter pillars are available for a new workspace. |
| **Calendar** | A monthly view with event chips, a day detail panel, and event creation and removal. |
| **App dock** | A visual set of user-managed links treated as apps, with recent items and shortcuts available from the workspace. |
| **Widgets** | Calendar, clock, upcoming agenda, and shortcuts widgets that can be positioned on the desk. |
| **Themes** | Light and dark themes, appearance preferences, and selectable desktop wallpapers. |
| **Settings** | Profile information and pillar management. |
| **Authentication** | Email/password registration and sign-in, password recovery, plus Google OAuth through Supabase. Authenticated workspace routes are protected by a route guard. |

The interface supports responsive layouts, light and dark themes, installable PWA metadata, persistent browser preferences, keyboard-friendly controls, and a focused visual language built from soft surfaces, subtle borders, and restrained motion.

## Technical architecture

Gardens Zero is a full-stack React application built with TanStack Start. File-based TanStack Router routes define the application surface, while TanStack Query coordinates server reads, writes, caching, and invalidation. Supabase provides authentication, database access, and row-level security.

| Layer | Implementation |
| --- | --- |
| Application | TanStack Start and React 19 |
| Routing | TanStack Router file-based routes |
| Build and server | Vite, with Nitro deployment integration when a preset is configured |
| Styling | Tailwind CSS v4 with project-specific design tokens |
| Components | Radix UI primitives and reusable application components |
| Data and auth | Supabase and `@supabase/supabase-js` |
| Client state | TanStack Query |
| Content and chat UI | AI SDK, Streamdown, Markdown, code, math, and Mermaid renderers |
| Interaction | Motion, Embla Carousel, and custom desk interactions |
| Quality tooling | TypeScript, ESLint, Prettier, and Zod |

## Local development

Bun is the preferred package manager for this repository. Copy `.env.example` to a local, untracked `.env.local` and set your Supabase project's `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` values before using authenticated features. If server-side admin operations require `SUPABASE_SERVICE_ROLE_KEY`, keep it server-only: it bypasses row-level security and must never be exposed through a `VITE_` variable. Do not commit `.env` files.

```bash
git clone https://github.com/Lz027/Gardens-zero.git
cd Gardens-zero
cp .env.example .env.local
bun install
bun run dev
```

The development server runs at `http://localhost:8080`.

## Repository structure

```text
src/
  routes/                    File-based routes, layouts, and route guards
  components/gardens/        Desk, chat, dock, widgets, pillars, calendar, and brand UI
  components/ui/             Reusable interface primitives
  integrations/supabase/     Browser/server clients and generated database types
  lib/                       Queries, auth helpers, theme, wallpaper, and utilities
  assets/                    Product and brand assets
  styles.css                Global theme tokens and application styles
supabase/
  config.toml                Supabase CLI project configuration
  migrations/                Ordered schema, feature, and security migrations
  gardens-zero-schema.sql    Core schema reference for manual inspection
public/
  manifest.webmanifest       PWA metadata
  favicon.png                Browser favicon
  apple-touch-icon.png       Mobile home-screen icon
```

## Application routes

| Route | Purpose |
| --- | --- |
| `/` | Public entry page that directs signed-in users to the workspace and new users to authentication. |
| `/auth` | Account creation, email/password sign-in, and Google OAuth. |
| `/home` | Authenticated desk and chat workspace. |
| `/calendar` | Authenticated monthly calendar and event management. |
| `/pillars/:pillar` | A single authenticated pillar and its entries. |
| `/dashboard` | Authenticated opportunity and application overview. |
| `/opportunities` | Browse opportunities and manage saved items and applications. |
| `/settings` | Authenticated profile, appearance, wallpaper, and pillar settings. |

The route tree is generated from the files in `src/routes`. The generated route manifest should not be edited manually.

## Database

The complete database setup is defined by the timestamped migrations in `supabase/migrations/`. For a fresh local Supabase stack, apply the chain with `supabase db reset`; for a linked remote project, review the migrations and then use `supabase db push`. The `supabase/gardens-zero-schema.sql` file is a useful core-schema reference, but it is not a replacement for the full migration chain: later migrations add chat and opportunity tables and convert pillar fields to text so custom pillar slugs are supported.

Workspace records are protected by row-level security and scoped to the authenticated user. Opportunity listings are readable when active; saved opportunities and applications are user-scoped. The opportunity migration seeds three clearly identified example listings with placeholder URLs; replace these with real data before production use.

| Data | Responsibility |
| --- | --- |
| `profiles` | Display name, biography, links, wallpaper, and theme preferences. |
| `pillars` and `pillar_entries` | Personal folders and progress/status entries. |
| `notes` and `note_folders` | Note content, spatial position, size, open/minimized state, and soft deletion. |
| `threads` and `messages` | Saved chat conversations and message history. |
| `events` | Calendar events and dates. |
| `opportunities`, `saved_opportunities`, and `applications` | Opportunity catalog, user saves, and application tracking. |
| `apps`, `recents`, `notifications`, and `settings` | Dock links, recent activity, alerts, and workspace preferences. |

Theme and selected workspace preferences also use browser persistence so the interface remains consistent between visits.

## Product direction

Gardens Zero is intentionally more flexible than a conventional productivity dashboard. Desktop mode gives notes a place and makes work spatial; chat mode provides a lower-friction, mobile-optimized way to capture ideas and continue conversations; pillars provide an adaptable vocabulary for grouping work; and the dock keeps important links close.

As a portfolio project, it demonstrates authenticated full-stack React development, route-level application structure, persistent CRUD workflows, responsive interaction design across desktop and mobile, Supabase row-level security, and the ability to carry a product concept from interface direction through working implementation.

## License

Gardens Zero is released under the MIT License. See [LICENSE](LICENSE) for the full license text.
