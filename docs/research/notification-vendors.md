# Hosted in-app notification vendors for Cadence

Research for [#4](https://github.com/kshill/cohort-005-project-ks1/issues/4), part of map [#3](https://github.com/kshill/cohort-005-project-ks1/issues/3). Researched 2026-12-18 from vendor pricing pages, official docs and SDK docs (via Context7). Prices and limits change, so check them again before signing up.

Cadence context: React Router 8.3 (framework mode, SSR), React 19.2, Tailwind 4, SQLite/Drizzle. "Auth" is the DevUI switcher: the session cookie holds a numeric user id (`getCurrentUserId` in `app/lib/session.ts`). Scope is in-app only.

## Recommendation

**Shortlist: Knock (first choice) and Novu (runner-up).**

- **Knock** has the cleanest fit with the DevUI switcher. The root loader signs a short-lived RS256 user token for whichever user the session holds, using `signUserToken` from the Node SDK. Switching users gives a new token on the next loader run. Knock has four engagement states (seen, read, interacted, archived), a managed websocket feed, and a free tier of 10,000 messages a month with no hard cap. Its prebuilt feed uses `rnf-` CSS classes and `--rnf-` CSS variables, not Tailwind. For a Tailwind look, use `renderItem` or the headless hooks.
- **Novu** is the best Tailwind fit: its `appearance.elements` accepts Tailwind class strings. It also offers the most states (read, seen, archived, snoozed), unlimited subscribers, and an open-source codebase. Identity is a simple HMAC-SHA256 of the subscriber id, computed with Node `crypto`, so it needs no vendor SDK and no expiry handling. The catch is the free tier: 10,000 workflow runs, only 5 workflows and 24-hour activity logs. The jump to Pro costs $30 a month for 20 workflows.

Courier is workable but heavier: its inbox is a wrapped Web Component themed with JS objects, and you mint tokens with a network call. MagicBell's free tier (1,000 deliveries a month) is too small to be comfortable. SuprSend is a credible newcomer, but its free in-app feed carries SuprSend branding.

## Comparison

| | Knock | Novu | Courier | MagicBell | SuprSend |
|---|---|---|---|---|---|
| React package | `@knocklabs/react` | `@novu/react` (React 18+, 19 supported) | `@trycourier/courier-react` (React 18+) | `@magicbell/react` | (not researched in depth) |
| Drop-in UI | `NotificationIconButton` + `NotificationFeedPopover`, `NotificationFeed` | `<Inbox />` (bell, popover, tabs, preferences) | `<CourierInbox />`, `<CourierInboxPopupMenu />` | `FloatingInbox`, `Inbox`, `ToastContainer`, `UserPreferences` | In-app feed |
| Styling control | `--rnf-` CSS variables, replaceable `rnf-` CSS, `renderItem`, headless hooks | `appearance` variables + `elements` that take **Tailwind class strings**, `renderNotification`, headless `useNotifications` | JS theme objects (`CourierInboxTheme`), custom list item renderer | Per-component CSS files, `--magicbell-*` variables, `className`/`unstyled` on buttons | n/a |
| Client identity | Public key + user id, plus an **RS256 JWT user token** (enhanced security mode) | App identifier + subscriber id, plus a **`subscriberHash` (HMAC-SHA256)** | User id + **JWT minted via `POST /auth/issue-token`** (a network call to Courier) | **HS256 User JWT** signed with the project secret | n/a |
| Server trigger | `knock.workflows.trigger(key, { recipients, data })` | `novu.trigger({ workflowId, to })` (`@novu/api`) | `client.send.message({ message: { to: { user_id }, ... } })` | `POST https://api.magicbell.com/v2/broadcasts` (Project JWT) | n/a |
| Real-time | Managed websocket | WebSocket | "Sync in real time" (transport not documented on the overview page) | "Persistent connection" (transport not named) | n/a |
| States | seen, read, interacted, archived | read, seen, archived, snoozed | read/unread, archive | read/unread, archive, delete (no "seen") | n/a |
| Free tier | 10,000 messages/mo, no hard cap, no card | 10,000 workflow runs/mo, unlimited subscribers, 5 workflows, 24h activity feed | 10,000 sends/mo | 1,000 deliveries/mo, 1 project | 10,000 notifications/mo, feed shows SuprSend branding |
| First paid step | Starter $250/mo (50k messages, then $0.005 each) | Pro $30/mo (30k runs, 20 workflows), Team $250/mo | Business $0.005 per send, pay as you go | Startup $249/mo (50k deliveries) | Essentials $100/mo (annual) |
| Path to email | Yes. Same workflow adds an email step, and Postmark is a supported provider (Knock bills it separately) | Yes. Workflows are multi-channel | Yes. Its core strength is multi-channel routing | Yes. Multi-channel | Yes |

## Details by question

### 1. React component and fit with React Router 8 + Tailwind

All four inboxes are client-side widgets: they open a websocket and authenticate in the browser. In Next.js they are documented as `"use client"` components ([Novu Next.js](https://docs.novu.co/platform/build-with-ai/skills)). In React Router SSR, render the bell from a component that runs in the browser only, using a `useEffect`-gated mount or a lazy import. The server renders a placeholder bell, and the vendor fetches nothing during SSR. This applies to every vendor, so it does not decide between them.

- **Knock**: providers `KnockProvider` (apiKey, user, userToken) and `KnockFeedProvider` (feedId), plus `NotificationIconButton` and `NotificationFeedPopover`. Styling options are `--rnf-` CSS variables, replacing the `rnf-` CSS entirely, `renderItem` on `NotificationFeed`, or headless hooks (`useAuthenticatedKnockClient`, `useNotifications`, `useNotificationStore`). Sources: [feed](https://docs.knock.app/in-app-ui/react/feed), [styling](https://docs.knock.app/in-app-ui/feeds/styling).
- **Novu**: one `<Inbox applicationIdentifier subscriber subscriberHash />` component. `appearance.baseTheme.variables` and `appearance.elements` accept Tailwind classes, as in `notificationItem: 'bg-gray-800 hover:bg-gray-700 p-4 rounded-md'`. `renderNotification` gives full control. The headless `useNotifications` hook includes real-time updates. Requires React 18 or later; React 19 is supported. Sources: [migration guide styling](https://docs.novu.co/platform/inbox/migration-guide), [customize items](https://docs.novu.co/platform/inbox/advanced-customization/customize-notification-items), [headless](https://docs.novu.co/platform/inbox/headless-mode), [overview](https://docs.novu.co/platform/inbox/overview).
- **Courier**: `@trycourier/courier-react` wraps the `@trycourier/courier-ui-inbox` Web Components. The old `@trycourier/react-inbox` is deprecated. Theming uses typed JS objects (`CourierInboxTheme`, `CourierInboxListItemTheme`), and list items can be replaced with a custom renderer. The parent element needs an explicit height. Sources: [Inbox overview](https://www.courier.com/docs/platform/inbox/inbox-overview), [courier-web README](https://github.com/trycourier/courier-web/blob/main/@trycourier/courier-react/README.md).
- **MagicBell**: `@magicbell/react` with subpath imports (`/context-provider`, `FloatingInbox`, `Inbox`, and others). The Provider takes only a User JWT `token`. Styling uses per-component CSS files and `--magicbell-*` variables. Source: [React SDK](https://www.magicbell.com/docs/libraries/magicbell-react).

### 2. Free tier and pricing shape

- **Knock**: Free gives up to 10,000 messages a month with no card required. Knock does not hard-cap; if you go over, it contacts you about billing. Starter is $250 a month, including 50,000 messages, then $0.005 each. A message is one message to one user on one channel, so in-app plus email counts as two. Messages blocked by preferences are not billed. ([pricing](https://knock.app/pricing))
- **Novu**: Free gives 10,000 workflow runs a month (no overage), unlimited subscribers, 5 workflows, 2 environments, 3 team members, a 24-hour activity feed and 24-hour delay or digest windows. Pro is $30 a month for 30,000 runs and 20 workflows, with extra runs at $1.20 per 1,000. Team is $250 a month. A run is one workflow for one subscriber, whatever the number of channels. ([pricing](https://novu.co/pricing)) The **5-workflow cap** matters: each Cadence event kind (refund requested, approved, and so on) is probably its own workflow.
- **Courier**: The Developer plan gives 10,000 sends a month free. Business costs $0.005 per send from the first send. A send is one template to one recipient, whatever the number of channels. The pricing page does not say which plan includes Inbox. ([pricing](https://www.courier.com/pricing))
- **MagicBell**: The Builder plan gives 1,000 deliveries a month, unlimited users and 1 project for free. Startup is $249 a month for 50,000 deliveries, then $0.0025 each. Deliveries are counted per channel. ([pricing](https://www.magicbell.com/pricing))
- **SuprSend** (newcomer): Free gives 10,000 notifications a month, but the in-app feed carries SuprSend branding. Essentials is $100 a month, billed annually. ([pricing](https://www.suprsend.com/pricing))

### 3. User identification and the DevUI switcher

Every vendor works the same way: the server proves to the vendor which user the browser is acting as. In Cadence, the root loader calls `getCurrentUserId(request)`, derives the vendor credential and returns it in loader data next to the user id. Switching users in DevUI changes the session cookie and revalidates the loaders, so the client gets a new credential, and the provider has to re-key on the user id. For Knock, re-key `KnockProvider`; for Novu, re-key `<Inbox>`. Use a stable, prefixed vendor id such as `cadence-user-42`, so that ids from dev and prod databases don't collide. Keep dev and prod in separate vendor environments.

- **Knock**: Enhanced security mode is **off by default**. While it is off, "a request with your public key can act as any user". That is convenient for a fake-auth dev app, but it must be switched on before real users arrive. When on, the client needs a JWT with the user id in `sub`, signed **RS256** with a private signing key from the dashboard (`KNOCK_SIGNING_KEY`). `signUserToken(userId, { expiresInSeconds })` defaults to 3,600 seconds. Signing is local, with no network call. ([security](https://docs.knock.app/in-app-ui/security-and-authentication))
- **Novu**: When HMAC encryption is on, the Inbox needs `subscriberHash = HMAC-SHA256(secretKey, subscriberId)` as lowercase hex. Without it, the Inbox will not load. The hash is computed with Node `crypto` and never expires. ([prepare for production](https://docs.novu.co/platform/inbox/prepare-for-production))
- **Courier**: The backend calls `POST /auth/issue-token` with scope `user_id:<id> inbox:read:messages inbox:write:events` and an `expires_in`; leaving it out "mints a token that never expires". The client calls `courier.shared.signIn({ userId, jwt })`. The SDK does not refresh tokens. Minting is **a network round trip on each issue**, which adds latency if done in the root loader. ([auth](https://www.courier.com/docs/platform/inbox/authentication))
- **MagicBell**: The User JWT is **HS256**, signed with the project secret, with claims `user_external_id` and/or `user_email` plus `api_key`. It is signed locally. ([user auth](https://www.magicbell.com/docs/api/authentication/user))

### 4. Server-side trigger from a route action

All four are a single awaited call from a `.server.ts` module inside an `action`, such as the refund approval action:

```ts
// Knock
await knock.workflows.trigger("refund-approved", { recipients: ["cadence-user-42"], data: { courseTitle } });
// Novu
await novu.trigger({ workflowId: "refund-approved", to: [{ subscriberId: "cadence-user-42" }], payload: { courseTitle } });
// Courier
await courier.send.message({ message: { to: { user_id: "cadence-user-42" }, template: "refund-approved", data: { courseTitle } } });
// MagicBell: POST https://api.magicbell.com/v2/broadcasts with a Project JWT bearer token
```

Sources: [Knock trigger](https://docs.knock.app/getting-started/quick-start/nextjs), [Novu trigger](https://docs.novu.co/platform/workflow/trigger-workflow), [Courier Node SDK](https://github.com/trycourier/courier-node/blob/main/README.md), [MagicBell API](https://www.magicbell.com/docs/api/reference). Knock, Novu and Courier create recipients on first trigger or identify (inline identification), so Cadence does not need to sync users up front.

### 5. Real-time and read state

- **Knock**: A managed websocket service pushes new feed messages. Statuses are seen, read, interacted and archived, all set through the client API. ([feeds overview](https://docs.knock.app/in-app-ui/feeds/overview))
- **Novu**: WebSocket updates. The notification list updates live when notifications arrive or change state (read, seen, archived, snoozed). ([useNotifications](https://docs.novu.co/platform/sdks/react/hooks/use-notifications))
- **Courier**: Inbox, toasts and preferences "sync in real time". The docs cover read/unread and archive (the theme exposes read, unread, archive and unarchive menu items). Opening a linked email marks the inbox copy read, if open tracking is on. ([overview](https://www.courier.com/docs/platform/inbox/inbox-overview))
- **MagicBell**: "a persistent connection". Read/unread, archive and delete are available; no seen state is documented. ([in-app channel](https://www.magicbell.com/docs/channels/in_app))

### 6. Path to email later

All four are multi-channel, and email is an extra step in the same workflow or template. With Knock, Novu and Courier, Postmark can be the email provider, so the existing Postmark account could move over later; that migration is out of scope for #3. Billing differs: Knock counts in-app plus email as two messages, while Novu (one run) and Courier (one send) count one per recipient whatever the channels.

## Not verified

- Retention of in-app messages on each free tier: neither the Knock nor the Novu pages say.
- Whether Courier's free Developer plan includes Inbox (the pricing page doesn't say).
- MagicBell's real-time transport and Node SDK package name.
- SuprSend's React SDK, beyond pricing.
- An actual SSR render of each package under React Router 8. The client-only mount is inferred from the Next.js `"use client"` guidance; check it with a prototype.
