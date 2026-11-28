# Everything Workspace

A local full-stack MVP for connected tasks, calendar blocks, notes, and meeting workspaces. Next.js, TypeScript, Tailwind CSS, shadcn/ui, cmdk, TanStack Query, Tiptap, Prisma, and PostgreSQL power the app.

## Run locally

1. Install Node.js 22 and either Docker with Compose or a PostgreSQL server.
2. Extract the project and open a terminal in the `everything-workspace` directory.
3. Copy `.env.example` to `.env`. In PowerShell use `Copy-Item .env.example .env`.
4. Run the following commands. If using an existing PostgreSQL server, set `DATABASE_URL` in `.env` and skip the Docker command.

   ```sh
   docker compose up -d
   npm ci
   npm run db:push
   npm run db:seed
   npm run dev
   ```

5. Open [http://127.0.0.1:3000](http://127.0.0.1:3000). The seed adds a workspace and three demo members for task assignment. The agenda uses the browser’s local time zone.
6. To compile and check the app, run `npm run build`. To serve that build locally, run `npm start`.

This MVP is a local single-workspace instance with demo membership. It binds to loopback in both start scripts. Before deploying it, add authenticated sessions and derive workspace membership and roles from each caller on every route. The demo database password is only for the supplied local Compose configuration.

## Try the connected workflow

- Press **Ctrl+K** or **Cmd+K**, choose **New meeting**, and set the start time. The event appears in the agenda and opens its own document with Agenda, Notes, and Decisions sections.
- Inside notes, type `/task` and then press Space or Enter. Enter a task title, select a member, and create the task. You can also select a line and choose **Action item** in the toolbar.
- Return to **Today** and drag the task onto the agenda. The calendar button on each task opens a date and time form for keyboard and touch users.
- Open the scheduled item and follow its backlink to the meeting. Reload the browser to check persistence.
- In a document, type `@` followed by Space or Enter to find a workspace item. Choose an item and use **Save notes** to persist the reference. Save ordinary editor changes with the same button. Conflicting saves report a revision error and preserve the draft in the editor.

## Project and task views

- Create a project from the command palette or **Projects**. Its brief supports the same block editor as notes. The project shows its linked tasks below the brief.
- Open a task to set its estimate, priority, tags, parent, prerequisite and project. The parent and prerequisite relationships reject cycles. This version supports one prerequisite and one project per task. The estimate sets the length of future time blocks.
- In **Tasks**, select **List**, **Kanban board**, **Gantt timeline**, or **Calendar**. A board move changes the original task, and both weekly views read its existing agenda blocks. The Gantt timeline shows scheduled days and prerequisite labels.
- Existing local installs keep their rows. Run `npm ci` and `npm run db:push` after replacing the source files to apply the additive task schema changes.

## Project structure

| Path | Purpose |
| --- | --- |
| `app/layout.tsx`, `app/page.tsx`, `app/styles.css` | Next.js entry points, theme and responsive styling |
| `app/api/workspace/route.ts` | Query endpoint, validation, mutations, transactions and revision checks |
| `features/workspace.tsx` | Shell, palette, capture forms, task inbox and agenda |
| `features/task-views.tsx` | Kanban, weekly timeline and calendar, task properties |
| `features/meeting-editor.tsx` | Tiptap blocks, slash action items, inline mentions and linked items |
| `components/ui/button.tsx` | shadcn/ui button used for primary actions |
| `lib/model.ts`, `lib/db.ts` | Shared API types and Prisma client |
| `prisma/schema.prisma`, `prisma/seed.mjs` | PostgreSQL models and demo membership |
| `compose.yaml`, `.env.example` | Local PostgreSQL and connection settings |

## Architecture

`Item` is the identity shared across views. A task has one `Task` row and can have several `TimeBlock` rows. A meeting item owns an `Event` and a `Document` in the same transaction. A note item owns just a document. A project is a workspace item with a brief and links to its member tasks. `Link` stores each relationship once and supports backwards navigation via the incoming relation. Composite foreign keys keep objects, links, assignees and blocks in their workspace.

The action-item mutation creates the task and its backlinks transactionally. The editor inserts the inline reference after the task exists. A document save updates its body and synchronizes its searchable reference links in one transaction. Therefore an action item already created remains visible in linked items if the following document save hits a revision conflict. The calendar and inbox use optimistic updates and refresh from the API after mutations.

## Scaling to multiple users

1. Add authentication and authorize each route using the session’s workspace membership. Separate viewer and editor permissions, scope queries to the active workspace and page large histories. Establish migration history with `prisma migrate dev` before maintaining a shared environment and use `prisma migrate deploy` during releases.
2. For task and calendar changes, write an outbox row in the same transaction as the mutation. Publish from a worker through an authenticated private workspace channel. Scope event payloads to item IDs and versions and invalidate the corresponding TanStack Query keys. Re-fetch when a subscription reconnects. See [Supabase Realtime authorization](https://supabase.com/docs/guides/realtime/authorization).
3. For simultaneous editing, use Tiptap Collaboration with Yjs and an authenticated WebSocket provider such as Hocuspocus. Check membership when joining each document room. Persist Yjs updates and periodically compact them. Keep action-item creation in the relational API and use stable item IDs for retries and references. See [Tiptap Collaboration](https://tiptap.dev/docs/editor/extensions/functionality/collaboration).
4. Use dedicated entities for recurrence, focus sessions, booking reservations, contacts, goals and habits. Feed automations from the outbox. Let the AI assistant propose explicit changes for approval before applying them.

The scaling features in this last section are architecture extensions. The runnable MVP covers the shell, Today agenda, tasks and notes, meeting workspace, projects, task views, and cross-item links.
