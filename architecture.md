# Action Messenger — Architecture & Setup Plan

> Messenger app built with Nuxt 3 + Vite, styled with Tailwind and shadcn-vue, deployed on Vercel.  
> Features: PWA install, Web Push notifications, messages that require user action (Acknowledge, Reply, Postpone). Postponed messages are re-triggered using Vercel Scheduled Functions (Cron).

---

## Tech Stack

- **Framework**: Nuxt 3 (Vite bundler)
- **UI**: Tailwind CSS + shadcn-vue (radix-vue primitives)
- **Auth & DB**: Supabase (Auth + Postgres + Realtime)
  - Alternative: Vercel Postgres + Lucia Auth
- **Notifications**: Web Push API (VAPID keys, `web-push` lib)
- **PWA**: `@vite-pwa/nuxt`
- **Background jobs**: Vercel Scheduled Functions (Cron)
- **Realtime in-app updates**: Supabase Realtime or Ably

---

## Dependency Setup

- Tailwind CSS and PostCSS
- shadcn-vue and radix-vue, plus tailwind-variants and clsx for styling helpers
- Nuxt PWA module (`@vite-pwa/nuxt`)
- Web Push (`web-push`) and validation (`zod`)
- Supabase client (`@supabase/supabase-js`)

---

## Tailwind + shadcn-vue

- Configure Tailwind in `nuxt.config.ts` and `tailwind.config.ts` with correct content globs.
- Add shadcn-vue UI primitives for consistent design.
- Components to include: Button, Dialog, Dropdown Menu, Toast, Tooltip, Sheet, Select, and Form primitives.

---

## PWA Configuration

- Use the Nuxt PWA module with a manifest specifying app name, icons, colors, and standalone display mode.
- Ensure a custom service worker is included to handle Web Push events and user actions on notifications.
- Provide maskable icons for Android/iOS installs.

---

## Push Notifications

1. **VAPID Keys**

   - Generate once and store in Vercel project env vars: `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT`.

2. **Client**

   - A composable (`usePush`) that requests permission, registers with the service worker, subscribes via PushManager, and sends the subscription JSON to the server.
   - A settings UI toggle to enable/disable notifications.

3. **Service Worker**

   - Handles `push` events: displays notifications with **Acknowledge**, **Reply**, and **Postpone** actions.
   - Handles `notificationclick` events: posts the chosen action to the server, or opens a reply page in the app.

4. **Server**
   - An API route to store user subscriptions.
   - An API route to send a message: saves to DB and triggers push to recipient’s subscriptions.
   - An API route to record user actions (ack, reply, postpone) and update DB accordingly.

---

## Database Schema

- **profiles**: user profile info linked to Supabase auth.
- **push_subscriptions**: stores user/device push subscription objects.
- **messages**: each message requires an action; includes fields for sender, recipient, content, status, and postpone time.
- **message_actions**: audit log of actions taken on messages (acknowledge, reply, postpone).

---

## UI Flows

- **Inbox**: `/messages` page with tabs for Pending, Postponed, Done.
- **Message detail**: `/messages/[id]` with an action bar (Ack button, Reply dialog, Postpone dropdown with durations).
- **Reply**: opens a modal to enter text.
- **Toolbar**: toggle notifications, profile, sign out.

---

## Cron Jobs (Vercel)

- A scheduled function that runs every few minutes.
- Finds postponed messages where `postpone_until <= now`.
- Updates status back to “pending” and re-sends push notifications.
- Configured in `vercel.json` with a cron schedule (e.g. every 5 minutes).

---

## Auth

- Use Supabase Auth (magic link or OAuth).
- Nuxt plugin for initializing Supabase client.
- Middleware to protect routes and redirect to login if unauthenticated.

---

## API Contracts

- **POST `/api/push/subscribe`**: stores a new push subscription for the current user.
- **POST `/api/messages/send`**: creates a new message, saves it, and pushes to recipient.
- **POST `/api/messages/action`**: records an action taken on a message (ack, reply, postpone).

---

## Deployment

- Run locally with `npm run dev`.
- Deploy to Vercel with `vercel`.
- Configure env vars:
  - `VAPID_PUBLIC_KEY`
  - `VAPID_PRIVATE_KEY`
  - `VAPID_SUBJECT`
  - `SUPABASE_URL`
  - `SUPABASE_ANON_KEY`

---

## Testing Checklist

- PWA installs correctly on desktop and mobile.
- Notification permission flow works and subscription is saved.
- Push arrives with interactive actions (Ack, Reply, Postpone).
- Actions update the server state.
- Postpone durations respected; cron re-triggers notifications.
- Realtime updates appear in UI without refresh.
- Invalid subscriptions are cleaned up gracefully.

---

## Stretch Goals

- Escalations after repeated postpones.
- Attachments (via Supabase storage).
- End-to-end encryption with WebCrypto.
- Multi-device subscription support.
