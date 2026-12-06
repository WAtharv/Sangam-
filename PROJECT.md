# Sangam

> **Sangam** (संगम, Sanskrit/Hindi for "confluence" — the meeting point of rivers) is a real-time group-trip coordination app built for travel crews exploring India together.

---

## 1. Problem Statement

Group travel in India — backpacking crews, college friend groups, families visiting bazaars, pilgrimage groups — runs into a specific, recurring set of coordination failures that generic trip planners (spreadsheets, WhatsApp, Google Maps) don't solve:

- **Groups scatter physically.** In crowded bazaars, train stations, or festival grounds, phone signal is patchy and it's hard to know where everyone is or agree on a place to regroup.
- **Money gets messy.** Street vendors and autos quote wildly different prices to different people; nobody remembers who paid for what, and there's no shared record of what a "fair price" actually is in a given location.
- **Food decisions stall the group.** Mixed diets (vegetarian, vegan, Jain, non-veg), allergies, and spice tolerance make "where should we eat?" a repeated, frustrating negotiation — often without anyone checking whether a place can actually accommodate everyone.
- **Safety has no lightweight channel.** If someone gets separated or needs help, there's no fast, location-aware way to alert the whole group short of a phone call.
- **Trip memories are scattered** across chat threads and camera rolls with no single record of what the group actually spent, ate, and did.

These problems disproportionately affect **budget/backpacker travelers and larger friend groups** (up to 15 people) navigating unfamiliar, dense environments — precisely the conditions common across Indian travel destinations.

## 2. Solution & Features

Sangam is a mobile-first (PWA + native Android wrapper) web app where a trip owner creates a trip, invites members via a shareable link, and the group coordinates everything in real time for the duration of the trip.

**Core features:**

- **Trip creation & invites** — create a trip with name/destination/dates, invite up to 15 members via a shareable join link.
- **Live member map** — Leaflet-based map showing every member's live (or simulated) location, with a distinct marker for active SOS alerts.
- **SOS alerts** — one-tap emergency alert that broadcasts a member's location to the whole group in real time; any member can mark it resolved.
- **Rally points ("smart meeting points")** — propose a meeting spot, group votes yes/no, and each member gets a live walking/driving ETA and route (via OSRM) once confirmed.
- **Group activity feed** — a unified, live-streaming feed (SOS alerts + rally points) so nobody misses what's happening.
- **Food coordination**
  - **Restaurant finder** with a **diet-compatibility score** (green/yellow/red "traffic light") computed per-restaurant against every member's diet type, allergies, and spice tolerance.
  - **Group polls** — propose 2–3 restaurant options, group votes, anyone can veto an option, poll auto-closes after a fixed window.
  - **Shared wishlist** of dishes/experiences the group wants to try.
- **Market price tracker** — log prices paid for goods (souvenirs, handicrafts, spices, sweets, clothing, electronics) with photo, location, and shop name, so the group can see fair local prices before haggling; supports offline queueing so entries aren't lost without signal.
- **Trip digest** — an auto-generated end-of-trip summary: top-voted restaurant, best deal logged, total/per-member spend, and a spending/activity heat map.
- **Push notifications** — real-time alerts (SOS, votes, rally confirmations) via Web Push in-browser/PWA, and Firebase Cloud Messaging for the native Android app.
- **Native Android app** — the same web app wrapped with Capacitor, auto-built and distributed via GitHub Actions + Firebase App Distribution on every push to `main`.
- **Onboarding profile** — diet type, allergies, and spice tolerance captured once per user and reused across every trip's food-scoring logic.

## 3. Existing Products & Innovation

**Existing landscape:**

| Category | Examples | Gap for group India travel |
|---|---|---|
| Generic trip planners | TripIt, Wanderlog, Google Trips (defunct) | Focus on itineraries/bookings, not live in-trip coordination or group decision-making. |
| Location sharing | WhatsApp/Google Maps live location | No structured meeting-point workflow, no ETA computation, no persistent group record. |
| Bill splitting | Splitwise | Tracks debts after the fact; doesn't help decide *where* to eat or *what's a fair price* in the moment. |
| Restaurant discovery | Zomato, Google Maps | No concept of a *group's* combined dietary constraints — a single filter can't represent "vegan + Jain + low spice tolerance" simultaneously. |
| Safety apps | Standalone SOS/panic-button apps | Disconnected from the trip/group context — no shared map, no group visibility. |

**What makes Sangam different:**

- **Group-aware food scoring** (`src/lib/foodScoring.ts`) — rather than a single filter, it computes a weighted compatibility score across *every* member's diet, allergy, and spice profile simultaneously, with human-readable reasons ("2 vegetarians: vegetarian options likely but unconfirmed").
- **Live-coordination primitives purpose-built for physical separation**: rally points with real routing ETAs, SOS with live map broadcast, and a unified real-time feed — not just static location pins.
- **Crowdsourced local price transparency** — a lightweight, photo-backed price log turns each trip into a small dataset of "what things actually cost here," directly targeting the tourist-pricing problem common in Indian markets.
- **Offline-resilient logging** — price entries queue locally and sync once connectivity returns (`useOfflineQueue.ts`), important in low-signal bazaars/stations.
- **One codebase, two delivery channels** — a single Next.js app is both an installable PWA and a native Android app (via Capacitor) with real native push notifications, avoiding a separate mobile codebase.

## 4. Project Overview

| | |
|---|---|
| **Name** | Sangam |
| **Package name** | `planner` (internal `package.json` name) |
| **Purpose** | Real-time coordination tool for group travel — safety, meeting points, food decisions, and price tracking, for the duration of a single trip |
| **Target users** | Groups of 2–15 friends/family traveling together, particularly backpackers and budget travelers navigating crowded/unfamiliar destinations in India |
| **Platforms** | Responsive web app (installable PWA) + native Android app (Capacitor wrapper) |
| **Production URL** | `https://sangam-phi.vercel.app` (configured as the Capacitor `server.url`) |
| **Android package ID** | `com.sangam.app` |

## 5. Tech Stack

**Frontend**
- [Next.js 16](https://nextjs.org) (App Router) — React framework, SSR + API routes
- [React 19](https://react.dev) / React DOM 19
- [TypeScript 5](https://www.typescriptlang.org)
- [Tailwind CSS 4](https://tailwindcss.com) (via `@tailwindcss/postcss`)
- [Framer Motion](https://www.framer.com/motion/) — animations
- [Leaflet](https://leafletjs.com) + [react-leaflet](https://react-leaflet.js.org) + `leaflet.heat` — interactive maps and the digest heat map
- [lucide-react](https://lucide.dev) — icon set

**Backend**
- Next.js Route Handlers (`src/app/api/**/route.ts`) — REST-style API, including Server-Sent Events (SSE) streaming endpoints
- [NextAuth.js](https://next-auth.js.org) (`next-auth`) — session-based auth (JWT strategy) with a Credentials provider
- [Mongoose](https://mongoosejs.com) — MongoDB ODM
- [MongoDB Atlas](https://www.mongodb.com/atlas) — primary datastore
- [bcryptjs](https://github.com/dcodeIO/bcrypt.js) — password hashing
- [web-push](https://github.com/web-push-libs/web-push) — Web Push (VAPID) notifications
- [firebase-admin](https://firebase.google.com/docs/admin/setup) — Firebase Cloud Messaging (native Android push)
- [Cloudinary](https://cloudinary.com) SDK — image hosting for price-log/market photos
- [sharp](https://sharp.pixelplumbing.com) — server-side image processing

**External geo/routing APIs**
- [Geoapify](https://www.geoapify.com) — place search / restaurant discovery (with a MongoDB-backed response cache, `GeoapifyCache`)
- [Nominatim](https://nominatim.org) (OpenStreetMap) — geocoding fallback (`src/lib/nominatim.ts`)
- [OSRM](http://project-osrm.org) — walking/driving route + ETA calculation for rally points and price-log directions

**Mobile / Native**
- [Capacitor 8](https://capacitorjs.com) — wraps the Next.js web app as a native Android app
  - `@capacitor/android`, `@capacitor/app`, `@capacitor/core`, `@capacitor/local-notifications`, `@capacitor/push-notifications`, `@capacitor/splash-screen`, `@capacitor/status-bar`
- Firebase Cloud Messaging (native push, via `google-services.json`)

**Tooling**
- ESLint 9 (`eslint-config-next`)
- `opentype.js` — used by the wordmark-generation script (`scripts/gen-wordmark.cjs`)
- GitHub Actions — Android CI build + Firebase App Distribution
- Vercel — production hosting for the web app

## 6. Architecture

Sangam is a single Next.js App Router application. The same deployed web app is:
1. served directly to browsers/PWA installs, and
2. loaded inside a Capacitor `WebView` shell for the native Android app (the Android project has no separate business logic — `capacitor.config.ts` points it at the live production URL).

```
┌─────────────────────────────┐        ┌──────────────────────────────┐
│  Browser / PWA               │        │  Android App (Capacitor)      │
│  (Web Push via VAPID)        │        │  (FCM native push)            │
└───────────────┬───────────────┘        └───────────────┬────────────────┘
                │  HTTPS                                  │  HTTPS (WebView → same URL)
                ▼                                          ▼
┌───────────────────────────────────────────────────────────────────────┐
│                     Next.js App (App Router)                          │
│  ┌─────────────┐   ┌─────────────────┐   ┌───────────────────────┐    │
│  │  Pages (SSR/ │   │  API Route       │   │  SSE Stream Routes    │    │
│  │  Client)     │   │  Handlers        │   │  (feed/polls/prices)  │    │
│  └─────────────┘   └────────┬────────┘   └───────────┬───────────┘    │
│                              │                         │               │
│                    ┌─────────▼─────────────────────────▼─────────┐    │
│                    │      lib/ (auth, tripAuth, geo, digest,      │    │
│                    │      foodScoring, poll, push, rallyPoint …)  │    │
│                    └─────────┬─────────────────────────┬─────────┘    │
└──────────────────────────────┼─────────────────────────┼──────────────┘
                                │                          │
                 ┌──────────────▼────────────┐   ┌────────▼─────────────┐
                 │   MongoDB Atlas (Mongoose) │   │  External services    │
                 │   Trip, User, Poll,        │   │  Geoapify, Nominatim,  │
                 │   PriceLog, RallyPoint,    │   │  OSRM, Cloudinary,     │
                 │   SosAlert, WishlistItem,  │   │  Firebase (FCM), Web   │
                 │   DeviceToken,             │   │  Push (VAPID)          │
                 │   PushSubscription,        │   └────────────────────────┘
                 │   GeoapifyCache (TTL)      │
                 └────────────────────────────┘
```

**Key design points:**
- **Auth**: NextAuth Credentials provider with JWT sessions; `requireTripMember()` (`src/lib/tripAuth.ts`) is the shared guard used by nearly every trip-scoped API route — it checks session validity, ObjectId validity, and trip membership in one call.
- **Real-time updates**: implemented via Server-Sent Events (`/api/trips/[tripId]/feed/stream`, `/polls/stream`, `/polls/[pollId]/stream`, `/prices/stream`) rather than WebSockets — simpler to run on serverless hosting.
- **Caching on serverless**: `GeoapifyCache` explicitly stores geocoding responses in MongoDB (with a TTL index) instead of an in-process `Map`, because Vercel serverless invocations don't reliably share memory across cold starts/containers.
- **Push notifications, two paths**: browser/PWA clients use the standard Push API + VAPID (`web-push`), because the Android WebView can't implement the Push API; the native Android app instead registers an FCM device token and receives push via `firebase-admin`.
- **Offline resilience**: the Market/price-logging UI queues writes locally (`useOfflineQueue.ts`) and replays them once connectivity returns, using a client-generated `clientId` that the API treats as an idempotency key (`PriceLog` has a unique `{tripId, clientId}` index).

## 7. Installation & Setup

### Prerequisites
- Node.js 20+ (CI uses Node 22)
- npm
- A MongoDB Atlas cluster (free tier is sufficient)
- A Cloudinary account (free tier)
- (Optional, for push notifications) VAPID keys and a Firebase project
- (Optional, for native Android builds) Android Studio / JDK 21 / Android SDK 36, or rely on the GitHub Actions workflow

### Setup

```bash
# 1. Clone and install
git clone <repo-url>
cd sangam
npm install

# 2. Configure environment variables
cp .env.local.example .env.local
# then edit .env.local — see Configuration section below

# 3. Run the dev server
npm run dev
```

Visit `http://localhost:3000`.

### Environment Variables

| Variable | Required | Purpose |
|---|---|---|
| `MONGODB_URI` | Yes | MongoDB Atlas connection string |
| `NEXTAUTH_SECRET` | Yes | Session/JWT signing secret (`openssl rand -base64 32`) |
| `NEXTAUTH_URL` | Yes | Base URL of the app (`http://localhost:3000` in dev) |
| `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME` | Yes | Cloudinary cloud name (client-visible) |
| `CLOUDINARY_API_KEY` | Yes | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Yes | Cloudinary API secret |
| `NEXT_PUBLIC_VAPID_PUBLIC_KEY` | For web push | Public VAPID key (`npx web-push generate-vapid-keys`) |
| `VAPID_PRIVATE_KEY` | For web push | Private VAPID key |
| `VAPID_SUBJECT` | For web push | `mailto:` contact for push subscriptions |
| `FIREBASE_PROJECT_ID` | For native push | Firebase project ID |
| `FIREBASE_CLIENT_EMAIL` | For native push | Firebase service-account client email |
| `FIREBASE_PRIVATE_KEY` | For native push | Firebase service-account private key |
| `GEOAPIFY_API_KEY` | For food/restaurant search | Geoapify Places API key |

## 8. Usage

```bash
npm run dev     # start dev server (localhost:3000)
npm run build   # production build
npm run start   # run the production build
npm run lint    # run ESLint
```

**Typical workflow:**
1. Register an account (`/register`) and complete onboarding (`/onboarding`) — diet type, allergies, spice tolerance.
2. From the dashboard (`/dashboard`), create a trip (name, destination, dates).
3. Share the generated invite link (`/trip/join/[tripId]`) with the group.
4. Inside a trip (`/trip/[tripId]`), members can:
   - view everyone's live location on the map,
   - trigger/resolve SOS alerts,
   - propose and vote on rally points,
   - open food coordination to search restaurants (diet-scored), run a poll, or manage the wishlist,
   - log market prices with photos,
   - end the trip (owner only) to generate the digest.
5. After a trip ends, view the auto-generated digest at `/trip/[tripId]/digest`.

### Native Android build

```bash
npx cap sync android
cd android
./gradlew assembleDebug
```

Or rely on `.github/workflows/android-build.yml`, which builds and (given the right secrets) auto-distributes debug APKs via Firebase App Distribution on every push to `main` that touches Android-related paths.

## 9. Configuration

| File | Purpose |
|---|---|
| `next.config.ts` | Next.js build configuration |
| `capacitor.config.ts` | Capacitor app ID/name, production server URL, splash screen, status bar, and local-notification styling for the Android wrapper |
| `tailwind.config.js` | Tailwind theme (custom `saffron`/`terracotta`/`forest`/`sand` color palette, `display` font) |
| `tsconfig.json` | TypeScript config; `@/*` path alias maps to `src/*` |
| `eslint.config.mjs` | ESLint rules (Next.js core-web-vitals + TypeScript) |
| `.env.local` / `.env.local.example` | Environment variables (see above) |
| `android/app/google-services.json` | Firebase config for native push (not committed; restored from a CI secret) |

**Customizable domain constants:**
- `MAX_TRIP_MEMBERS = 15` (`src/models/Trip.ts`)
- `POLL_DURATION_MS = 10 minutes`, `MIN/MAX_POLL_OPTIONS = 2–3` (`src/models/Poll.ts`)
- `CACHE_TTL_SECONDS = 600` for Geoapify responses (`src/models/GeoapifyCache.ts`)
- `PRICE_LOG_CATEGORIES` (`src/lib/priceLogCategories.ts`)
- `DIET_TYPES`, `SPICE_TOLERANCES`, `ALLERGY_OPTIONS` (`src/models/User.ts`)

## 10. API Reference

All routes are Next.js Route Handlers under `src/app/api/`. Unless noted, requests require a valid NextAuth session (cookie-based), and trip-scoped routes additionally require the caller to be a member of that trip (enforced by `requireTripMember`). Responses are JSON except where marked SSE.

### Auth
| Method | Route | Description |
|---|---|---|
| `POST` | `/api/auth/signup` | Create a new user account (name, email, password) |
| `*` | `/api/auth/[...nextauth]` | NextAuth.js handler (sign in/out, session, CSRF) |
| `POST` | `/api/user/onboarding` | Save diet type, allergies, spice tolerance for the current user |

### Trips
| Method | Route | Description |
|---|---|---|
| `POST` | `/api/trips` | Create a trip |
| `GET` | `/api/trips/[tripId]` | Get trip details, members, live locations, active-SOS flags |
| `POST` | `/api/trips/[tripId]/join` | Join a trip via invite link |
| `POST` | `/api/trips/[tripId]/end` | End a trip (owner only) — marks it `completed`, enables the digest |
| `POST` | `/api/trips/[tripId]/location` | Update the current member's live/simulated location |

### Group coordination (feed / SOS / rally points)
| Method | Route | Description |
|---|---|---|
| `GET` | `/api/trips/[tripId]/feed` | Fetch the combined SOS + rally-point activity feed |
| `GET` (SSE) | `/api/trips/[tripId]/feed/stream` | Live stream of feed updates |
| `POST` | `/api/trips/[tripId]/sos` | Raise an SOS alert at a location |
| `POST` | `/api/trips/[tripId]/sos/[alertId]/resolve` | Mark an SOS alert resolved |
| `GET` | `/api/trips/[tripId]/rally-points` | List rally points for the trip |
| `POST` | `/api/trips/[tripId]/rally-points` | Propose a new rally point |
| `POST` | `/api/trips/[tripId]/rally-points/[rallyId]/vote` | Vote yes/no on a proposed rally point |
| `GET` | `/api/trips/[tripId]/rally-points/[rallyId]/directions` | Get route/ETA to a rally point for the current user |

### Food coordination
| Method | Route | Description |
|---|---|---|
| `GET` | `/api/trips/[tripId]/restaurants` | Search nearby restaurants, scored per-member diet compatibility |
| `GET` | `/api/trips/[tripId]/polls` | List polls |
| `POST` | `/api/trips/[tripId]/polls` | Create a restaurant poll (2–3 options) |
| `GET` (SSE) | `/api/trips/[tripId]/polls/stream` | Live stream of poll list updates |
| `GET` (SSE) | `/api/trips/[tripId]/polls/[pollId]/stream` | Live stream of a single poll's votes/vetoes |
| `POST` | `/api/trips/[tripId]/polls/[pollId]/vote` | Cast/change a vote on a poll option |
| `POST` | `/api/trips/[tripId]/polls/[pollId]/veto` | Veto a poll option |
| `GET` | `/api/trips/[tripId]/wishlist` | List wishlist items |
| `POST` | `/api/trips/[tripId]/wishlist` | Add a wishlist item |
| `DELETE` | `/api/trips/[tripId]/wishlist/[itemId]` | Remove a wishlist item |

### Market / price tracking
| Method | Route | Description |
|---|---|---|
| `GET` | `/api/trips/[tripId]/prices` | List logged prices |
| `POST` | `/api/trips/[tripId]/prices` | Log a price entry (idempotent via `clientId`) |
| `GET` (SSE) | `/api/trips/[tripId]/prices/stream` | Live stream of new price logs |
| `GET` | `/api/trips/[tripId]/prices/[priceLogId]/directions` | Get route/directions to a logged price's location |

### Shared utilities
| Method | Route | Description |
|---|---|---|
| `GET` | `/api/geocode` | Geocode a place name (Nominatim, with server-side fallback) |
| `POST` | `/api/upload` | Upload an image to Cloudinary (used by price logs/market photos) |
| `POST` | `/api/push/subscribe` | Register a browser Web Push subscription |
| `POST` | `/api/push/unsubscribe` | Remove a Web Push subscription |
| `POST` | `/api/push/register-device` | Register a native FCM device token (Android app) |

**Example — create a trip:**
```http
POST /api/trips
Content-Type: application/json

{
  "name": "Rajasthan Road Trip",
  "destination": "Jaipur, India",
  "destLat": 26.9124,
  "destLng": 75.7873,
  "startDate": "2026-10-01",
  "endDate": "2026-10-07"
}
```
```json
// 201 Created
{ "id": "66f1a2b3c4d5e6f7a8b9c0d1" }
```

**Example — raise an SOS alert:**
```http
POST /api/trips/{tripId}/sos
Content-Type: application/json

{ "lat": 26.9124, "lng": 75.7873 }
```
```json
// 201 Created
{
  "alert": {
    "id": "66f...",
    "userId": "66f...",
    "userName": "Asha",
    "lat": 26.9124,
    "lng": 75.7873,
    "resolved": false,
    "createdAt": "2026-09-03T10:15:00.000Z"
  }
}
```

## 11. Database Schema

MongoDB collections (Mongoose models, `src/models/`):

**User**
| Field | Type | Notes |
|---|---|---|
| `name`, `email` (unique), `password` | String | `password` is bcrypt-hashed |
| `dietType` | enum: `veg`, `non-veg`, `jain`, `vegan` | |
| `allergies` | String[] | from `Peanuts, Tree Nuts, Dairy, Gluten, Soy, Shellfish, Eggs` |
| `spiceTolerance` | enum: `low`, `medium`, `high` | |
| `onboardingComplete` | Boolean | |
| `location` | `{ lat, lng, mode: real\|simulated, updatedAt }` | subdocument |

**Trip**
| Field | Type | Notes |
|---|---|---|
| `name`, `destination` | String | |
| `destLat`, `destLng` | Number | optional |
| `startDate`, `endDate` | Date | |
| `createdBy` | ObjectId → User | |
| `memberIds` | ObjectId[] → User | max 15 (`MAX_TRIP_MEMBERS`) |
| `status` | enum: `active`, `completed` | |
| `endedAt` | Date | optional |

**Poll** (restaurant voting)
| Field | Type | Notes |
|---|---|---|
| `tripId` | ObjectId → Trip | indexed |
| `options[]` | `{ osmId, name, lat, lng, cuisine, score, light, reasons[] }` | 2–3 options |
| `votes[]` | `{ userId, osmId, votedAt }` | |
| `vetoes[]` | `{ userId, osmId, vetoedAt }` | |
| `status` | enum: `open`, `closed` | |
| `closesAt` | Date | opens for `POLL_DURATION_MS` (10 min) |

**RallyPoint**
| Field | Type | Notes |
|---|---|---|
| `tripId` | ObjectId → Trip | indexed |
| `proposedBy`, `proposedByName` | ObjectId / String | |
| `lat`, `lng`, `locationName` | | |
| `meetTimeLabel` | String | |
| `status` | enum: `proposed`, `confirmed`, `cancelled` | |
| `votes[]` | `{ userId, vote: yes\|no, votedAt }` | |
| `etas[]` | `{ userId, userName, durationSeconds, distanceMeters, routeGeoJson }` | populated via OSRM |

**SosAlert**
| Field | Type | Notes |
|---|---|---|
| `tripId`, `userId`, `userName` | | |
| `lat`, `lng` | | |
| `resolved`, `resolvedAt` | | |

**PriceLog** (market tracker)
| Field | Type | Notes |
|---|---|---|
| `tripId`, `userId`, `clientId` | | unique `{tripId, clientId}` index for offline-retry idempotency |
| `itemName`, `priceInr` | | |
| `lat`, `lng`, `locationName`, `shopName` | | |
| `category` | enum (`PRICE_LOG_CATEGORIES`) | Sweets, Clothing, Souvenirs, Electronics, Handicrafts, Spices, Other |
| `imageUrl` | String | Cloudinary URL |
| `loggedAt` | Date | |

**WishlistItem**: `tripId`, `name`, `addedBy`, `createdAt`

**DeviceToken** (native push): `userId`, `token` (unique), `platform: android\|ios`

**PushSubscription** (web push): `userId`, `endpoint` (unique), `keys: { p256dh, auth }`

**GeoapifyCache**: `cacheKey` (unique), `features` (Mixed), TTL-indexed `createdAt` (expires after `CACHE_TTL_SECONDS = 600`)

**Relationships:** `Trip` 1—N `Poll`/`RallyPoint`/`SosAlert`/`PriceLog`/`WishlistItem`; `Trip` M—N `User` via `memberIds`; every sub-resource references `userId`/`createdBy` back to `User`.

## 12. Folder Structure

```
sangam/
├── android/                     # Capacitor-generated native Android project
│   └── app/                     # Gradle app module (google-services.json restored at CI time)
├── assets/                      # Source icons/splash assets for Capacitor asset generation
├── capacitor/                   # Capacitor web asset output (webDir)
├── scripts/
│   └── gen-wordmark.cjs         # Generates the wordmark asset via opentype.js
├── src/
│   ├── app/
│   │   ├── api/                 # Route Handlers (REST + SSE) — see API Reference
│   │   │   ├── auth/            # signup, [...nextauth]
│   │   │   ├── geocode/
│   │   │   ├── push/            # subscribe, unsubscribe, register-device
│   │   │   ├── trips/           # trip CRUD + nested sub-resources
│   │   │   │   └── [tripId]/
│   │   │   │       ├── feed/, sos/, rally-points/, polls/, prices/, wishlist/,
│   │   │   │       ├── restaurants/, location/, join/, end/, route.ts
│   │   │   ├── upload/
│   │   │   └── user/onboarding/
│   │   ├── dashboard/           # Trip list / creation
│   │   ├── login/, register/    # Auth pages
│   │   ├── onboarding/          # Diet profile setup
│   │   ├── trip/[tripId]/       # Main trip dashboard + digest subpage
│   │   ├── trip/join/[tripId]/  # Invite-link landing page
│   │   ├── layout.tsx, page.tsx, globals.css
│   ├── components/
│   │   ├── dashboard/           # TripCard, CreateTripModal, CopyInviteLink
│   │   ├── trip/
│   │   │   ├── coordination/    # GroupFeed, RallyPointButton/Modal, SosButton
│   │   │   ├── digest/          # DigestHeatMap (+Inner client component)
│   │   │   ├── food/            # FoodSection, GroupPoll, RestaurantFinder
│   │   │   ├── market/          # MarketSection, MarketFeed, LogPriceModal, WishlistPanel
│   │   │   ├── TripMap(Inner), LocationProvider, LocationModeToggle, ...
│   │   ├── AuthCard, AuthProvider, Navbar, Hero, HeroCarousel, Features, Footer, ...
│   ├── lib/                     # Server/shared logic — auth, tripAuth, geo, geoapify,
│   │                             # nominatim, osrm, digest, foodScoring, poll, rallyPoint,
│   │                             # groupFeed, push/webPush/pushNotify, cloudinary, mongodb
│   ├── models/                  # Mongoose schemas (see Database Schema)
│   └── types/                   # next-auth.d.ts (session/user type augmentation)
├── public/                      # Static assets
├── capacitor.config.ts
├── next.config.ts
├── tailwind.config.js
├── tsconfig.json
├── package.json
└── .env.local.example
```

## 13. Dependencies

**Production** (`package.json`):

| Package | Version | Purpose |
|---|---|---|
| `next` | 16.3.0 | Framework |
| `react` / `react-dom` | 19.2.8 | UI |
| `next-auth` | ^4.24.15 | Authentication |
| `mongoose` | ^9.9.2 | MongoDB ODM |
| `bcryptjs` | ^3.0.3 | Password hashing |
| `cloudinary` | ^2.10.0 | Image hosting |
| `firebase-admin` | ^14.2.0 | Native push (FCM) |
| `web-push` | ^3.6.7 | Browser push (VAPID) |
| `leaflet` / `react-leaflet` | ^1.9.4 / ^5.0.0 | Maps |
| `leaflet.heat` | ^0.2.0 | Digest heat map layer |
| `framer-motion` | ^13.1.0 | Animation |
| `lucide-react` | ^1.31.0 | Icons |
| `@capacitor/core`, `android`, `app`, `local-notifications`, `push-notifications`, `splash-screen`, `status-bar` | ^8.x | Native Android wrapper |

**Development:**

| Package | Version | Purpose |
|---|---|---|
| `typescript` | ^5 | Type checking |
| `eslint` / `eslint-config-next` | ^9 / 16.3.0 | Linting |
| `tailwindcss` / `@tailwindcss/postcss` | ^4 | Styling |
| `sharp` | ^0.35.3 | Image processing |
| `opentype.js` | ^2.0.0 | Wordmark generation script |
| `@capacitor/cli`, `@capacitor/assets` | ^8.5.0 / ^3.0.5 | Android build/asset tooling |
| `@types/*` | — | Type definitions |

## 14. Testing

No automated test suite is currently configured in this repository (no `test` script, no test framework dependency). Quality is currently maintained via:
- `npm run lint` — ESLint (`eslint-config-next`, TypeScript-aware)
- TypeScript strict mode (`tsconfig.json`) — compile-time checks
- Manual verification in-browser (dev server) and on-device (Android debug builds via Firebase App Distribution)

**Recommended if adding tests:** unit tests for pure logic in `src/lib/` (`foodScoring.ts`, `digest.ts`, `poll.ts`, `geo.ts` are all side-effect-free and straightforward to test), and integration tests for API routes against a test MongoDB instance.

## 15. Deployment

**Web app (Vercel):**
- Production is deployed at `https://sangam-phi.vercel.app`.
- Standard Next.js build: `npm run build` → `npm run start`, or Vercel's native Next.js pipeline.
- Requires all environment variables from the Configuration section to be set in the Vercel project.

**Android app (GitHub Actions):** `.github/workflows/android-build.yml`
- Triggers on push to `main` touching `android/**`, `capacitor.config.ts`, `capacitor/**`, `assets/**`, `package.json`/`package-lock.json`, or the workflow file itself; also supports manual `workflow_dispatch`.
- Steps: checkout → Node 22 → `npm ci` → `npx cap sync android` → JDK 21 → Android SDK (`platforms;android-36`, `build-tools;36.0.0`) → restore debug keystore + `google-services.json` from secrets → `./gradlew assembleDebug` → upload APK artifact → auto-distribute to Firebase App Distribution (`sangam-testers` group).
- Required repo secrets: `ANDROID_DEBUG_KEYSTORE_BASE64` (required), `GOOGLE_SERVICES_JSON_BASE64` (optional — enables native push), `FIREBASE_SERVICE_ACCOUNT_JSON_BASE64` (optional — enables auto-distribution).

## 16. Known Issues / Limitations

- **No automated test suite** — regressions rely on manual testing and TypeScript/ESLint checks.
- **Trip size capped at 15 members** (`MAX_TRIP_MEMBERS`) — a deliberate limit, not currently configurable per-trip.
- **Diet/allergy scoring is heuristic**, based on OSM/Geoapify tags which are often incomplete — the app explicitly surfaces "unconfirmed" reasons rather than guaranteeing accuracy, but real-world dietary safety (esp. allergies) should still be confirmed with venue staff.
- **Location can be "simulated"** (`LocationMode`) for testing/demo purposes — this exists in the schema and should be clearly distinguished from real GPS data in any safety-critical UI.
- **Native push depends on optional CI secrets** — an Android build without `GOOGLE_SERVICES_JSON_BASE64` ships without working native push notifications.
- **iOS is not currently supported** — Capacitor config and CI only target Android; `DeviceToken.platform` includes an `ios` enum value but there's no iOS build pipeline yet.
- **Geoapify cache TTL (10 min)** means restaurant search results can be briefly stale after real-world changes.

## 17. Roadmap / Future Improvements

Not tracked in-repo as a formal roadmap; based on current gaps, natural next steps include:
- Automated test coverage (unit tests for `src/lib/`, integration tests for API routes)
- iOS app support via Capacitor
- Configurable per-trip member limits
- Richer digest exports (shareable image/PDF summary)
- Expense splitting/settlement on top of the existing price log data

## 18. Contributing Guidelines

No `CONTRIBUTING.md` is present in this repository. This project follows standard conventions:
- Route handlers under `src/app/api/` follow the `requireTripMember` pattern for trip-scoped resources — reuse it rather than re-implementing auth/membership checks.
- Shared business logic belongs in `src/lib/`, not inline in route handlers or components.
- Run `npm run lint` before submitting changes.
- This project is built on a modified/prerelease version of Next.js — per `AGENTS.md`, consult `node_modules/next/dist/docs/` for current API behavior before assuming standard Next.js conventions apply.

## 19. License

No `LICENSE` file is present in this repository. All rights reserved by the project owner unless a license is added.

## 20. Contact / Credits

- **Repository owner (GitHub):** KunalCodeCraft02
- Built with Next.js, MongoDB Atlas, Cloudinary, Geoapify, OpenStreetMap (Nominatim/OSRM), and Firebase.
