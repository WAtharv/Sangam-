# Sangam

Real-time group-trip coordination app for travel crews exploring India together — live location, SOS alerts, meeting-point routing, diet-aware food decisions, and crowdsourced price tracking, in one mobile-first web app and native Android wrapper.

## 📌 Overview

**Sangam** (संगम, Sanskrit/Hindi for "confluence") is a Next.js application built for groups of 2–15 people traveling together in India. A trip owner creates a trip, invites members via a shareable link, and for the duration of the trip the group coordinates safety, meeting points, food, and spending in real time from a shared trip dashboard. The same codebase is served as an installable PWA and wrapped as a native Android app via Capacitor.

## 🎯 Problem Statement

Group travel in India — backpacking crews, college friend groups, families visiting bazaars, pilgrimage groups — runs into recurring coordination failures that generic tools don't solve:

- Groups scatter in crowded bazaars, train stations, or festival grounds where phone signal is patchy, making it hard to know where everyone is or agree on a place to regroup.
- Street vendors and autos quote wildly different prices to different people, and there's no shared record of what a fair price actually is in a given location.
- Mixed diets (vegetarian, vegan, Jain, non-veg), allergies, and spice tolerance make "where should we eat?" a repeated negotiation, often without checking whether a venue can accommodate everyone.
- There's no fast, location-aware way to alert the group if someone gets separated or needs help.
- Trip records end up scattered across chat threads and camera rolls, with no single record of what the group spent, ate, and did.

## 💡 Solution

Sangam gives each trip a shared, real-time coordination space: a live member map with SOS broadcasting, rally points with routed ETAs, a group activity feed, diet-scored restaurant search with group polling, a photo-backed market price log with offline queueing, and an auto-generated end-of-trip digest. Real-time updates are delivered via Server-Sent Events rather than WebSockets, keeping the app deployable on serverless hosting (Vercel).

## ✨ Key Features

**Trip & group management**
- Trip creation (name, destination, dates) with a shareable invite link, capped at 15 members per trip.
- Onboarding profile (diet type, allergies, spice tolerance) captured once per user and reused across every trip.

**Safety & coordination**
- Live member map (Leaflet) showing every member's live or simulated location, with distinct markers for active SOS alerts.
- One-tap SOS alerts that broadcast a member's location to the group in real time; any member can mark one resolved.
- Rally points — propose a meeting spot, group votes yes/no, and each member gets a live walking/driving route and ETA (via OSRM) once confirmed.
- A unified, live-streaming group activity feed combining SOS alerts and rally points.

**Food coordination**
- Restaurant finder with a diet-compatibility score (green/yellow/red) computed per-restaurant against every member's diet, allergies, and spice tolerance, with human-readable reasons.
- Group polls — propose 2–3 restaurant options, vote, veto, auto-close after a fixed window.
- Shared wishlist of dishes/experiences the group wants to try.

**Market price tracking**
- Log prices paid for goods (souvenirs, handicrafts, spices, sweets, clothing, electronics) with photo, location, and shop name.
- Offline-resilient logging — entries queue locally and sync once connectivity returns, using a client-generated idempotency key.

**Trip digest**
- Auto-generated end-of-trip summary: top-voted restaurant, best deal logged, total/per-member spend, and a spending/activity heat map.

**Notifications & platform**
- Real-time push notifications (SOS, votes, rally confirmations) via Web Push/VAPID in the browser/PWA, and Firebase Cloud Messaging in the native Android app.
- Native Android app (Capacitor wrapper around the same Next.js app), auto-built and distributed via GitHub Actions + Firebase App Distribution on every push to `main`.

## 🏗️ System Architecture

Sangam is a single Next.js App Router application. The same deployed web app is served directly to browsers/PWA installs, and loaded inside a Capacitor WebView shell for the native Android app — the Android project carries no separate business logic; `capacitor.config.ts` points it at the live production URL.

```mermaid
flowchart TB
    subgraph Clients
        Browser["Browser / PWA<br/>(Web Push via VAPID)"]
        Android["Android App (Capacitor)<br/>(FCM native push)"]
    end

    subgraph NextApp["Next.js App (App Router)"]
        Pages["Pages (SSR / Client)"]
        API["API Route Handlers"]
        SSE["SSE Stream Routes<br/>(feed / polls / prices)"]
        Lib["lib/ — auth, tripAuth, geo,<br/>digest, foodScoring, poll,<br/>push, rallyPoint …"]
        Pages --> Lib
        API --> Lib
        SSE --> Lib
    end

    subgraph Data["MongoDB Atlas (Mongoose)"]
        Models["Trip, User, Poll, PriceLog,<br/>RallyPoint, SosAlert, WishlistItem,<br/>DeviceToken, PushSubscription,<br/>GeoapifyCache (TTL)"]
    end

    subgraph External["External Services"]
        Geo["Geoapify (places)"]
        Nom["Nominatim (geocoding)"]
        OSRM["OSRM (routing)"]
        Cloud["Cloudinary (images)"]
        FB["Firebase (FCM)"]
    end

    Browser -- HTTPS --> NextApp
    Android -- "HTTPS (WebView)" --> NextApp
    Lib --> Data
    Lib --> External
```

**Key design points:**
- **Auth**: NextAuth Credentials provider with JWT sessions; `requireTripMember()` (`src/lib/tripAuth.ts`) is the shared guard used by nearly every trip-scoped API route — it checks session validity, ObjectId validity, and trip membership in one call.
- **Real-time updates**: implemented via Server-Sent Events (`/feed/stream`, `/polls/stream`, `/polls/[pollId]/stream`, `/prices/stream`) rather than WebSockets — simpler to run on serverless hosting.
- **Caching on serverless**: `GeoapifyCache` stores geocoding responses in MongoDB with a TTL index instead of an in-process cache, because Vercel serverless invocations don't reliably share memory across cold starts/containers.
- **Push notifications, two paths**: browser/PWA clients use the standard Push API + VAPID (`web-push`); the native Android app registers an FCM device token and receives push via `firebase-admin`, since the Android WebView can't implement the browser Push API.
- **Offline resilience**: the market/price-logging UI queues writes locally (`useOfflineQueue.ts`) and replays them once connectivity returns, using a client-generated `clientId` as an idempotency key (`PriceLog` has a unique `{tripId, clientId}` index).

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Next.js 16 (App Router) | Framework — SSR, routing, API route handlers |
| React 19 / React DOM 19 | UI |
| TypeScript 5 | Static typing |
| Tailwind CSS 4 | Styling (`@tailwindcss/postcss`) |
| Framer Motion | UI animation |
| Leaflet / react-leaflet / leaflet.heat | Interactive maps and the digest heat map |
| lucide-react | Icon set |
| NextAuth.js (Credentials provider, JWT) | Session-based authentication |
| Mongoose | MongoDB ODM |
| MongoDB Atlas | Primary datastore |
| bcryptjs | Password hashing |
| web-push | Web Push (VAPID) notifications |
| firebase-admin | Firebase Cloud Messaging (native Android push) |
| Cloudinary SDK | Image hosting for price-log/market photos |
| sharp | Server-side image processing |
| Geoapify | Place search / restaurant discovery, cached in MongoDB (`GeoapifyCache`) |
| Nominatim (OpenStreetMap) | Geocoding fallback |
| OSRM | Walking/driving route + ETA calculation |
| Capacitor 8 | Wraps the Next.js web app as a native Android app |
| opentype.js | Wordmark asset generation (`scripts/gen-wordmark.cjs`) |
| ESLint 9 (`eslint-config-next`) | Linting |
| GitHub Actions | Android CI build + Firebase App Distribution |
| Vercel | Production hosting for the web app |

## 📂 Project Structure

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
│   │   ├── api/                 # Route Handlers (REST + SSE)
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
│   │   └── layout.tsx, page.tsx, globals.css
│   ├── components/
│   │   ├── dashboard/           # TripCard, CreateTripModal, CopyInviteLink
│   │   ├── trip/
│   │   │   ├── coordination/    # GroupFeed, RallyPointButton/Modal, SosButton
│   │   │   ├── digest/          # DigestHeatMap (+Inner client component)
│   │   │   ├── food/            # FoodSection, GroupPoll, RestaurantFinder
│   │   │   ├── market/          # MarketSection, MarketFeed, LogPriceModal, WishlistPanel
│   │   │   └── TripMap(Inner), LocationProvider, LocationModeToggle, ...
│   │   └── AuthCard, AuthProvider, Navbar, Hero, HeroCarousel, Features, Footer, ...
│   ├── lib/                     # Server/shared logic — auth, tripAuth, geo, geoapify,
│   │                             # nominatim, osrm, digest, foodScoring, poll, rallyPoint,
│   │                             # groupFeed, push/webPush/pushNotify, cloudinary, mongodb
│   ├── models/                  # Mongoose schemas
│   └── types/                   # next-auth.d.ts (session/user type augmentation)
├── public/                      # Static assets (icons, service worker)
├── capacitor.config.ts
├── next.config.ts
├── tailwind.config.js
├── tsconfig.json
├── package.json
└── .env.local.example
```

**Notable pieces:**
- `src/lib/tripAuth.ts` — `requireTripMember()`, the shared guard for nearly every trip-scoped API route.
- `src/lib/foodScoring.ts` — computes the per-restaurant diet-compatibility score.
- `src/lib/geoapifyCache.ts` / `src/models/GeoapifyCache.ts` — MongoDB-backed TTL cache for Geoapify responses.
- `src/models/` — Mongoose schemas for every collection (see [Database](#️-database)).

## 🔄 System Workflow

```mermaid
flowchart TD
    A[Register account] --> B[Complete onboarding:<br/>diet, allergies, spice tolerance]
    B --> C[Create trip on dashboard]
    C --> D[Share invite link]
    D --> E[Members join trip]
    E --> F{Inside trip dashboard}
    F --> G[View live member map]
    F --> H[Raise / resolve SOS]
    F --> I[Propose & vote on rally point]
    F --> J[Search restaurants<br/>diet-scored]
    F --> K[Run restaurant poll]
    F --> L[Log market price + photo]
    I --> M[OSRM computes route/ETA per member]
    J --> N[Geoapify search + diet scoring]
    K --> O[Group votes / vetoes, auto-closes]
    L --> P[Offline queue syncs on reconnect]
    F --> Q[Owner ends trip]
    Q --> R[Auto-generated trip digest:<br/>top restaurant, best deal,<br/>spend totals, heat map]
```

## 🔌 API Documentation

All routes are Next.js Route Handlers under `src/app/api/`. Unless noted, requests require a valid NextAuth session (cookie-based), and trip-scoped routes additionally require the caller to be a member of that trip (enforced by `requireTripMember`). Responses are JSON except where marked SSE.

**Auth**

| Method | Route | Purpose |
|---|---|---|
| POST | `/api/auth/signup` | Create a new user account (name, email, password) |
| * | `/api/auth/[...nextauth]` | NextAuth.js handler (sign in/out, session, CSRF) |
| POST | `/api/user/onboarding` | Save diet type, allergies, spice tolerance for the current user |

**Trips**

| Method | Route | Purpose |
|---|---|---|
| POST | `/api/trips` | Create a trip |
| GET | `/api/trips/[tripId]` | Get trip details, members, live locations, active-SOS flags |
| POST | `/api/trips/[tripId]/join` | Join a trip via invite link |
| POST | `/api/trips/[tripId]/end` | End a trip (owner only) — marks it `completed`, enables the digest |
| POST | `/api/trips/[tripId]/location` | Update the current member's live/simulated location |

**Group coordination**

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/trips/[tripId]/feed` | Fetch the combined SOS + rally-point activity feed |
| GET (SSE) | `/api/trips/[tripId]/feed/stream` | Live stream of feed updates |
| POST | `/api/trips/[tripId]/sos` | Raise an SOS alert at a location |
| POST | `/api/trips/[tripId]/sos/[alertId]/resolve` | Mark an SOS alert resolved |
| GET | `/api/trips/[tripId]/rally-points` | List rally points for the trip |
| POST | `/api/trips/[tripId]/rally-points` | Propose a new rally point |
| POST | `/api/trips/[tripId]/rally-points/[rallyId]/vote` | Vote yes/no on a proposed rally point |
| GET | `/api/trips/[tripId]/rally-points/[rallyId]/directions` | Get route/ETA to a rally point for the current user |

**Food coordination**

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/trips/[tripId]/restaurants` | Search nearby restaurants, scored per-member diet compatibility |
| GET | `/api/trips/[tripId]/polls` | List polls |
| POST | `/api/trips/[tripId]/polls` | Create a restaurant poll (2–3 options) |
| GET (SSE) | `/api/trips/[tripId]/polls/stream` | Live stream of poll list updates |
| GET (SSE) | `/api/trips/[tripId]/polls/[pollId]/stream` | Live stream of a single poll's votes/vetoes |
| POST | `/api/trips/[tripId]/polls/[pollId]/vote` | Cast/change a vote on a poll option |
| POST | `/api/trips/[tripId]/polls/[pollId]/veto` | Veto a poll option |
| GET | `/api/trips/[tripId]/wishlist` | List wishlist items |
| POST | `/api/trips/[tripId]/wishlist` | Add a wishlist item |
| DELETE | `/api/trips/[tripId]/wishlist/[itemId]` | Remove a wishlist item |

**Market / price tracking**

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/trips/[tripId]/prices` | List logged prices |
| POST | `/api/trips/[tripId]/prices` | Log a price entry (idempotent via `clientId`) |
| GET (SSE) | `/api/trips/[tripId]/prices/stream` | Live stream of new price logs |
| GET | `/api/trips/[tripId]/prices/[priceLogId]/directions` | Get route/directions to a logged price's location |

**Shared utilities**

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/geocode` | Geocode a place name (Nominatim, with server-side fallback) |
| POST | `/api/upload` | Upload an image to Cloudinary (used by price logs/market photos) |
| POST | `/api/push/subscribe` | Register a browser Web Push subscription |
| POST | `/api/push/unsubscribe` | Remove a Web Push subscription |
| POST | `/api/push/register-device` | Register a native FCM device token (Android app) |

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

## 🗄️ Database

MongoDB Atlas via Mongoose. Collections/models (`src/models/`):

| Model | Key fields | Notes |
|---|---|---|
| `User` | `name`, `email` (unique), `password` (bcrypt-hashed), `dietType` (`veg`/`non-veg`/`jain`/`vegan`), `allergies[]`, `spiceTolerance` (`low`/`medium`/`high`), `onboardingComplete`, `location` (`lat`, `lng`, `mode`, `updatedAt`) | |
| `Trip` | `name`, `destination`, `destLat`/`destLng`, `startDate`/`endDate`, `createdBy` → User, `memberIds[]` → User, `status` (`active`/`completed`), `endedAt` | Max 15 members (`MAX_TRIP_MEMBERS`) |
| `Poll` | `tripId` → Trip, `options[]` (`osmId`, `name`, `lat`, `lng`, `cuisine`, `score`, `light`, `reasons[]`), `votes[]`, `vetoes[]`, `status` (`open`/`closed`), `closesAt` | 2–3 options, open for `POLL_DURATION_MS` (10 min) |
| `RallyPoint` | `tripId` → Trip, `proposedBy`, `lat`/`lng`/`locationName`, `meetTimeLabel`, `status` (`proposed`/`confirmed`/`cancelled`), `votes[]`, `etas[]` (`durationSeconds`, `distanceMeters`, `routeGeoJson`) | ETAs populated via OSRM |
| `SosAlert` | `tripId`, `userId`, `userName`, `lat`/`lng`, `resolved`, `resolvedAt` | |
| `PriceLog` | `tripId`, `userId`, `clientId`, `itemName`, `priceInr`, `lat`/`lng`/`locationName`/`shopName`, `category`, `imageUrl`, `loggedAt` | Unique `{tripId, clientId}` index for offline-retry idempotency |
| `WishlistItem` | `tripId`, `name`, `addedBy`, `createdAt` | |
| `DeviceToken` | `userId`, `token` (unique), `platform` (`android`/`ios`) | Native FCM push |
| `PushSubscription` | `userId`, `endpoint` (unique), `keys` (`p256dh`, `auth`) | Browser Web Push |
| `GeoapifyCache` | `cacheKey` (unique), `features`, TTL-indexed `createdAt` | Expires after `CACHE_TTL_SECONDS` (600s) |

**Relationships:** `Trip` has one-to-many `Poll` / `RallyPoint` / `SosAlert` / `PriceLog` / `WishlistItem`; `Trip` has a many-to-many relationship with `User` via `memberIds`; every sub-resource references `userId`/`createdBy` back to `User`.

## 📊 Data Sources

- **Geoapify Places API** — restaurant/place search, with responses cached in MongoDB (`GeoapifyCache`) for 10 minutes to reduce API calls on serverless deploys.
- **Nominatim (OpenStreetMap)** — geocoding fallback (`src/lib/nominatim.ts`).
- **OSRM** — walking/driving route geometry and ETA computation for rally points and price-log directions.
- **User-submitted data** — trip details, live/simulated member locations, SOS alerts, rally points, poll votes/vetoes, wishlist items, and market price logs (with Cloudinary-hosted photos) are all generated by app users during a trip.

## ⚙️ Installation & Setup

### Prerequisites
- Node.js 20+ (CI uses Node 22)
- npm
- A MongoDB Atlas cluster (free tier is sufficient)
- A Cloudinary account (free tier)
- Optional, for push notifications: VAPID keys and a Firebase project
- Optional, for native Android builds: Android Studio / JDK 21 / Android SDK 36, or rely on the GitHub Actions workflow

### Setup

```bash
# 1. Clone and install
git clone <repo-url>
cd sangam
npm install

# 2. Configure environment variables
cp .env.local.example .env.local
# then edit .env.local — see Environment Variables below

# 3. Run the dev server
npm run dev
```

Visit `http://localhost:3000`.

## 🔐 Environment Variables

| Variable | Purpose | Required |
|---|---|---|
| `MONGODB_URI` | MongoDB Atlas connection string | Yes |
| `NEXTAUTH_SECRET` | Session/JWT signing secret (`openssl rand -base64 32`) | Yes |
| `NEXTAUTH_URL` | Base URL of the app (`http://localhost:3000` in dev) | Yes |
| `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name (client-visible) | Yes |
| `CLOUDINARY_API_KEY` | Cloudinary API key | Yes |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret | Yes |
| `NEXT_PUBLIC_VAPID_PUBLIC_KEY` | Public VAPID key (`npx web-push generate-vapid-keys`) | For web push |
| `VAPID_PRIVATE_KEY` | Private VAPID key | For web push |
| `VAPID_SUBJECT` | `mailto:` contact for push subscriptions | For web push |
| `FIREBASE_PROJECT_ID` | Firebase project ID | For native push |
| `FIREBASE_CLIENT_EMAIL` | Firebase service-account client email | For native push |
| `FIREBASE_PRIVATE_KEY` | Firebase service-account private key | For native push |
| `GEOAPIFY_API_KEY` | Geoapify Places API key | For food/restaurant search |

`.env.example` format:
```env
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/planner?retryWrites=true&w=majority
NEXTAUTH_SECRET=replace-with-a-random-secret
NEXTAUTH_URL=http://localhost:3000
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret
NEXT_PUBLIC_VAPID_PUBLIC_KEY=replace-with-generated-public-key
VAPID_PRIVATE_KEY=replace-with-generated-private-key
VAPID_SUBJECT=mailto:you@example.com
FIREBASE_PROJECT_ID=your-firebase-project-id
FIREBASE_CLIENT_EMAIL=firebase-adminsdk-xxxxx@your-project.iam.gserviceaccount.com
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nreplace-with-generated-key\n-----END PRIVATE KEY-----\n"
GEOAPIFY_API_KEY=your-geoapify-key
```

## 🚀 Running the Project

```bash
npm run dev     # start dev server — http://localhost:3000
npm run build   # production build
npm run start   # run the production build
npm run lint    # run ESLint
```

**Native Android build:**
```bash
npx cap sync android
cd android
./gradlew assembleDebug
```
Or rely on `.github/workflows/android-build.yml`, which builds and (given the right secrets) auto-distributes debug APKs via Firebase App Distribution on every push to `main` that touches Android-related paths.

## 🖥️ User Interface

- **Landing page** — hero, feature overview, footer (`src/components/Hero.tsx`, `HeroCarousel.tsx`, `Features.tsx`, `Footer.tsx`).
- **`/login`, `/register`** — authentication pages.
- **`/onboarding`** — one-time diet type, allergy, and spice-tolerance profile setup, reused across every trip.
- **`/dashboard`** — list of the user's trips and trip creation (`TripCard`, `CreateTripModal`, `CopyInviteLink`).
- **`/trip/join/[tripId]`** — invite-link landing page for joining a trip.
- **`/trip/[tripId]`** — main trip dashboard: live member map (`TripMap`), SOS button, rally-point proposal/voting, group activity feed, food section (restaurant finder, group poll, wishlist), and market section (price logging, market feed).
- **`/trip/[tripId]/digest`** — end-of-trip digest with a spending/activity heat map.

No screenshots are currently included in the repository.

## 📈 Results / Output

- A live, shared trip map with member locations and active SOS markers.
- Confirmed rally points with per-member walking/driving routes and ETAs.
- Diet-compatibility scores (green/yellow/red) with human-readable reasons for each restaurant search result.
- Restaurant poll outcomes (winning option, per-option votes/vetoes).
- A logged history of market prices with photos, locations, and shop names, viewable by the whole group.
- An end-of-trip digest: top-voted restaurant, best deal logged, total/per-member spend, and a spending/activity heat map.

## 🧪 Testing

No automated test suite is currently configured in this repository — there is no `test` script and no test framework dependency in `package.json`. Quality is currently maintained via:
- `npm run lint` — ESLint (`eslint-config-next`, TypeScript-aware)
- TypeScript strict mode (`tsconfig.json`) — compile-time checks
- Manual verification in-browser (dev server) and on-device (Android debug builds via Firebase App Distribution)

## 🚢 Deployment

**Web app:**
- Production is deployed on Vercel.
- Standard Next.js build: `npm run build` → `npm run start`, or Vercel's native Next.js pipeline.
- Requires all environment variables listed above to be set in the Vercel project.

**Android app (`.github/workflows/android-build.yml`):**
- Triggers on push to `main` touching `android/**`, `capacitor.config.ts`, `capacitor/**`, `assets/**`, `package.json`/`package-lock.json`, or the workflow file itself; also supports manual `workflow_dispatch`.
- Steps: checkout → Node 22 → `npm ci` → `npx cap sync android` → JDK 21 → Android SDK (`platforms;android-36`, `build-tools;36.0.0`) → restore debug keystore + `google-services.json` from secrets → `./gradlew assembleDebug` → upload APK artifact → auto-distribute to Firebase App Distribution (`sangam-testers` group).
- Required repo secrets: `ANDROID_DEBUG_KEYSTORE_BASE64` (required), `GOOGLE_SERVICES_JSON_BASE64` (optional — enables native push), `FIREBASE_SERVICE_ACCOUNT_JSON_BASE64` (optional — enables auto-distribution).

## 🔒 Security Considerations

- **Authentication**: NextAuth.js Credentials provider with JWT sessions.
- **Password storage**: passwords are hashed with bcryptjs before being stored.
- **Authorization**: trip-scoped API routes are gated by `requireTripMember()` (`src/lib/tripAuth.ts`), which validates session, ObjectId format, and trip membership before allowing access.
- **Secrets handling**: MongoDB, Cloudinary, VAPID, Firebase, and Geoapify credentials are all read from environment variables, never committed (`.env.local` is gitignored; only `.env.local.example` with placeholder values is checked in).
- **Android signing secrets**: the debug keystore and `google-services.json` are restored from GitHub Actions secrets at build time rather than committed to the repository.

## ⚠️ Limitations

- No automated test suite — regressions rely on manual testing and TypeScript/ESLint checks.
- Trip size is capped at 15 members (`MAX_TRIP_MEMBERS`), not currently configurable per trip.
- Diet/allergy scoring is heuristic, based on OSM/Geoapify tags that are often incomplete — the app surfaces "unconfirmed" reasons rather than guaranteeing accuracy; real-world dietary safety (especially allergies) should still be confirmed with venue staff.
- Location can be marked "simulated" (`LocationMode`) for testing/demo purposes and should be clearly distinguished from real GPS data in any safety-critical context.
- Native push depends on optional CI secrets — an Android build without `GOOGLE_SERVICES_JSON_BASE64` ships without working native push notifications.
- iOS is not currently supported — Capacitor config and CI target Android only; `DeviceToken.platform` includes an `ios` enum value but there's no iOS build pipeline.
- Geoapify cache TTL is 10 minutes, so restaurant search results can be briefly stale after real-world changes.

## 🔮 Future Scope

Not tracked in-repo as a formal roadmap; based on current gaps, natural next steps include:
- Automated test coverage (unit tests for `src/lib/`, integration tests for API routes).
- iOS app support via Capacitor.
- Configurable per-trip member limits.
- Richer digest exports (shareable image/PDF summary).
- Expense splitting/settlement built on top of the existing price log data.

## 📋 Usage Example

1. Register an account at `/register` and complete onboarding at `/onboarding` (diet type, allergies, spice tolerance).
2. From `/dashboard`, create a trip with a name, destination, and dates.
3. Share the generated invite link (`/trip/join/[tripId]`) with the group.
4. Inside `/trip/[tripId]`, members view everyone's live location on the map, trigger/resolve SOS alerts, propose and vote on rally points, search diet-scored restaurants and run a poll, manage the wishlist, and log market prices with photos.
5. The trip owner ends the trip when it's over; the app generates a digest, viewable at `/trip/[tripId]/digest`.

## ❓ Troubleshooting

| Issue | Likely cause / fix |
|---|---|
| `npm run dev` fails to connect to the database | `MONGODB_URI` missing or incorrect in `.env.local`; verify the MongoDB Atlas cluster allows connections from your IP. |
| Sign-in fails / session errors | `NEXTAUTH_SECRET` or `NEXTAUTH_URL` missing/misconfigured in `.env.local`. |
| Image uploads fail | Cloudinary env vars (`NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`) missing or incorrect. |
| Restaurant search returns no results | `GEOAPIFY_API_KEY` missing, invalid, or rate-limited. |
| Browser push notifications don't arrive | VAPID keys not configured, or the user hasn't granted browser notification permission. |
| Native Android push doesn't work | `google-services.json` not present in `android/app/`, or `FIREBASE_PROJECT_ID`/`FIREBASE_CLIENT_EMAIL`/`FIREBASE_PRIVATE_KEY` not set. |
| Android build fails in CI | Required secret `ANDROID_DEBUG_KEYSTORE_BASE64` missing from repo secrets. |
| Type errors referencing Next.js APIs that "should" exist | This project runs on a modified/prerelease version of Next.js — consult `node_modules/next/dist/docs/` (see `AGENTS.md`) rather than assuming stock Next.js behavior. |

## 📝 Additional Notes

- The internal `package.json` name is `planner`; the product name is Sangam.
- This project is built on a modified/prerelease version of Next.js. Per `AGENTS.md`, consult `node_modules/next/dist/docs/` for current API behavior before assuming standard Next.js conventions apply.
- Shared business logic lives in `src/lib/`, not inline in route handlers or components — trip-scoped routes should reuse `requireTripMember()` rather than re-implementing auth/membership checks.
- Customizable domain constants: `MAX_TRIP_MEMBERS = 15` (`src/models/Trip.ts`); `POLL_DURATION_MS` (10 min) and `MIN/MAX_POLL_OPTIONS` (2–3) (`src/models/Poll.ts`); `CACHE_TTL_SECONDS = 600` (`src/models/GeoapifyCache.ts`); `PRICE_LOG_CATEGORIES` (`src/lib/priceLogCategories.ts`); `DIET_TYPES`, `SPICE_TOLERANCES`, `ALLERGY_OPTIONS` (`src/models/User.ts`).
