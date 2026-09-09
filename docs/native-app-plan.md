# Cragward: native iOS + Android plan

*Written 2026-09-09, in response to "what would it take to make this an actual app
for iPhones and Androids?" Read `docs/growth-architecture-plan.md` first; this is
the detailed build-out of its Stage 3, plus one significant correction to it.*

---

## 0. The honest read before the plan

The plan below is real and complete. Read this section first anyway, because the
plan costs 3 to 5 months of your available time and the evidence does not yet
justify starting it.

**What the database actually says today (queried 2026-09-09):**

| Signal | Reality |
|---|---|
| Signed-up users | 5 |
| Contributors who are not Cole | 1 |
| Approach trails recorded by anyone | 0 |
| Contributions in the last 30 days | 8, and 7 of them are Cole's |

Several of those five accounts share your surname. The app has never had the
public launch that `docs/launch-kit.md` was written for: that checklist is still
unticked.

**Why this matters for the store question specifically:** nobody discovers a
climbing app by searching the App Store. Store presence buys credibility and
durable offline storage. It does not buy distribution at this stage. The thing
currently limiting Cragward is not that it is missing from two stores, it is that
approximately one person other than you has ever added beta to it. Shipping to
the stores does not change that number, and it costs the months that would.

"People really like it" is the same signal we calibrated before, and it is still
the weakest one available. Liking an idea is free. The tripwires that would mean
something are unchanged and none have fired:

- **T1** strangers come back a second week
- **T2** a stranger contributes beta without being asked
- **T3** someone asks for a region you do not cover
- **T4** someone recognises the app at a crag

**Recommendation: launch publicly first (1 to 2 sessions of work, already
written), watch for T1 through T3 for a month, and start the native build when
one fires.** Section 6 has a cheap Android-only shortcut you can take in the
meantime that costs $25 and about two sessions, which is the right "smallest real
version" move if you want store presence sooner.

If you have read this and still want to go native now, that is a legitimate
product-owner call, it is your project, and the plan below is complete and
sequenced so you can start at Phase 0 tomorrow.

---

## 1. Correcting the growth plan

`docs/growth-architecture-plan.md` (Stage 3) says going native is:

> "a packaging step at a milestone, not a rewrite, because the data layer is
> already isolated (CLAUDE.md rule 2)."

**That is half right, and the wrong half is expensive.**

Right half: the *data* layer really is portable. Supabase, IndexedDB via `idb`,
the outbox, auth caching, and every module in `src/data/` run unchanged inside a
native WebView. CLAUDE.md rule 2 genuinely pays off here.

Wrong half: the **offline map is not part of that data layer**, and it does not
survive the port. Today the hero feature works like this:

- `src/lib/tiles.js` fetches tile URLs and relies on the **service worker**
  (Workbox runtime caching, `vite.config.js`) to store the responses
- `src/data/areas.js` detects eviction by reading the **Cache API**
  (`caches.keys()`, `caches.open('openfreemap-tiles')`)

**Capacitor does not support service workers.** It serves the app from
`capacitor://localhost` (iOS, WKWebView custom scheme) and `https://localhost`
(Android, asset loader). Service workers do not run in that context. So on day
one of a naive Capacitor wrap, "Save area offline" silently stops working, which
is the entire product.

The offline tile store has to be rebuilt on the native filesystem. That is the
single largest line item in this plan and the growth doc did not account for it.

**The good news, and it is genuinely good:** that rebuild is not wasted work, it
is *the whole point*. Filesystem storage in an excluded-from-backup directory is
durable. iOS does not evict it under storage pressure. So the rewrite that costs
the most is also the thing that kills the iOS eviction problem, which is evidence
gate (a) for going native in the first place. The cost and the benefit are the
same work.

---

## 2. Everything in the codebase that breaks or needs replacing

Audited against the current tree. Each of these is a real, located change.

### Blockers (the app is broken or rejected without these)

| # | Item | Where | Why |
|---|---|---|---|
| B1 | Offline tile cache | `src/lib/tiles.js`, `vite.config.js` | Service worker does not exist in Capacitor. Hero feature dies. |
| B2 | Eviction detection | `src/data/areas.js:60` | Reads the Cache API, which will be empty forever. Would false-alarm on every launch. |
| B3 | Magic-link redirect | `src/data/auth.js:15` | `window.location.origin` becomes `capacitor://localhost`. Supabase cannot redirect there without deep-link setup. Sign-in is dead. |
| B4 | No account deletion | nowhere in the codebase | Apple Guideline 5.1.1(v): any app offering account creation must offer in-app account deletion. Automatic rejection. |
| B5 | No privacy policy | nowhere | Required by both stores, and required to fill in Apple privacy labels and Google Data safety. |
| B6 | Apple Guideline 4.2 (minimum functionality) | whole app | A thin website wrapper gets rejected. We pass only by shipping real native capability: offline maps, background GPS, push. This is a reason to do B1 properly, not a formality. |

### Needs a native plugin (works in the browser, not in the wrapper)

| # | Item | Where | Replacement |
|---|---|---|---|
| N1 | Directions handoff | `src/lib/directions.js:8` (`window.open`) | `@capacitor/browser` or a native intent / URL scheme |
| N2 | Geolocation | `src/App.jsx:573,612` | `@capacitor/geolocation`, plus background mode for trail recording, the real native win |
| N3 | Screen wake lock | `src/App.jsx:683` | `@capacitor-community/keep-awake` |
| N4 | Share and clipboard | `src/lib/share.js` | `@capacitor/share` |
| N5 | Photo picking | `src/components/NotesPhotos.jsx:203` | `@capacitor/camera`. Bonus: it hands back JPEG, so the HEIC decoder we just shipped is unnecessary on native and the 2.7 MB dependency can be dropped from that build. |
| N6 | Persistent-storage request | `src/lib/storage.js` | Meaningless natively; the filesystem is already durable. Guard it. |
| N7 | Cached identity | `src/data/auth.js` (`localStorage`) | Works, but `@capacitor/preferences` is durable across OS cleanups. Worth swapping. |

### Becomes dead code on native

| # | Item | Where |
|---|---|---|
| D1 | Install guide, the whole component and `beforeinstallprompt` | `src/components/InstallGuide.jsx`, `src/lib/install.js` |
| D2 | Service worker update prompt | `src/App.jsx:478-486` |
| D3 | "Add to home screen" footer link | `src/components/AuthSheet.jsx:166` |

These must be behind a platform check, not deleted, because the web app keeps
using them. That argues for a small `src/lib/platform.js` seam.

---

## 3. The build plan, phase by phase

Each phase ends somewhere you can stop. Estimates are in *sessions* (one session
is roughly 3 to 5 hours, per CLAUDE.md).

### Phase 0: prerequisites you should do even if you never go native (2 to 3 sessions)

These are store blockers that are also just correct things to have.

1. **Account deletion** (B4). A "Delete my account" flow in the account sheet
   that removes the auth user and either anonymises or removes their
   contributions. Needs a Supabase Edge Function, because deleting an auth user
   requires the service-role key, which must never touch the client.
   *Decision needed from you: when someone deletes their account, do their pins
   and trails disappear (the crag loses that beta) or stay with the author shown
   as "a climber"? I would keep the beta and anonymise it, and say so plainly in
   the UI, but it is your call.*
2. **Privacy policy and terms** (B5). A real page at `cragward.com/privacy`
   stating what you collect (email, contributions, coarse analytics), that photos
   are public, and how to delete an account. Ship as a static route.
3. **Platform seam** (`src/lib/platform.js`). One module that answers "am I web
   or native", so D1 through D3 can be gated cleanly instead of scattering checks.

**Stop point:** the web app is store-eligible and more legally sound. Nothing
native yet, nothing wasted if you stop here.

### Phase 1: the offline storage rewrite (4 to 6 sessions, the hard one)

The big item, and worth doing *before* Capacitor because it improves the PWA too.

1. Introduce a **tile-store interface** in `src/lib/` with two implementations:
   Cache API (today's behaviour, web) and Filesystem (native). Same shape:
   `put(z,x,y,bytes)`, `get`, `has`, `count`, `clear`.
2. Point `downloadArea()` and `checkOfflineHealth()` at the interface rather than
   at `caches` directly. Fixes B1 and B2 in one move.
3. Wire MapLibre to read tiles from the store when offline. This is the fiddly
   part: a custom protocol handler or request transformer, so map requests hit
   local bytes instead of the network.
4. **Consider doing the web implementation on OPFS rather than the Cache API.**
   The Origin Private File System is meaningfully more eviction-resistant than the
   Cache API on iOS Safari. That would reduce the eviction problem *in the PWA
   today*, for users who never install a native app.

**Stop point:** the PWA is more robust offline, and the hardest native
prerequisite is done and tested on the web, where debugging is easy.

### Phase 2: Capacitor shell and the build pipeline (2 to 3 sessions)

1. `npm i @capacitor/core @capacitor/cli && npx cap init`, add `@capacitor/ios`
   and `@capacitor/android`.
2. `capacitor.config.ts`: app id (`com.cragward.app`), name, `webDir: 'dist'`.
3. Solve the **Mac problem** (section 5). Android can be built on your Windows
   machine today. iOS cannot.
4. Get a debug build onto a real Android phone. First native run.

**Stop point:** Cragward launches as a real app on an Android device.

### Phase 3: native plugin swaps (2 to 3 sessions)

Work through N1 to N7 behind the Phase 0 platform seam, and gate D1 to D3.
Background geolocation for trail recording is the headline feature here: it is the
thing the web app fundamentally cannot do (recording stops when the screen
sleeps), and it is a strong Guideline 4.2 answer.

**Stop point:** feature parity plus background trail recording.

### Phase 4: deep links and auth (2 to 3 sessions)

1. Custom scheme (`cragward://`) plus **Universal Links (iOS)** and **App Links
   (Android)**, so `cragward.com/route/123` opens the app. Both need a file served
   from the domain: `.well-known/apple-app-site-association` and
   `.well-known/assetlinks.json`, which is easy on GitHub Pages via `public/`.
2. Fix `redirectTo()` (B3) to return the right target per platform, and add the
   new URLs to Supabase Authentication, URL Configuration.
3. Handle the inbound link with `@capacitor/app`'s `appUrlOpen` and complete the
   Supabase session.

**Watch out:** magic-link sign-in on mobile is genuinely finicky, because the link
opens in the mail app's browser, not your app. Budget an extra session. This is
the most likely phase to overrun.

### Phase 5: store assets and listings (2 to 3 sessions)

Icons at every required size, splash screens, 6.7" and 5.5" iPhone screenshots,
Android feature graphic, descriptions, keywords, support URL, age rating, Apple
privacy labels, Google Data safety form, export-compliance declaration.

Tedious, not hard. The screenshot shot-list in `docs/launch-kit.md` section 3 is
reusable.

### Phase 6: submission and review (1 to 3 weeks calendar; 1 to 2 sessions per rejection)

Apple review is typically 24 to 48 hours per attempt now, but **expect at least
one rejection.** The two likely reasons, both anticipated above: Guideline 4.2
(answer: offline maps and background GPS are native capabilities) and 5.1.1(v)
(answer: Phase 0 shipped account deletion). Google is faster and looser, though
new personal developer accounts can face extra testing requirements.

**Total: roughly 14 to 22 sessions, so 3 to 5 months at 3 to 5 hours per week.**

---

## 4. What it costs in money

| Item | Cost | Notes |
|---|---|---|
| Apple Developer Program | $99/year, recurring | Non-negotiable for the App Store. Stop paying and the app comes down. |
| Google Play developer account | $25 one-time | |
| Mac for iOS builds | $0 to $600 | See section 5 |
| Domain | $0 | Already owned |
| Supabase | $0 now, $25/mo later | Free tier is fine at 5 users. Pro when storage or auth volume needs it, already anticipated in CLAUDE.md |
| Push notifications | $0 | Firebase Cloud Messaging free tier is ample |

**Year one: $124 if you already have Mac access, about $625 if you buy a used Mac
mini. Year two onward: $99/year.**

The real cost is not the money. It is the 3 to 5 months, and the fact that from
then on every change ships through two review queues instead of `npm run deploy`.

---

## 5. The Mac problem (you are on Windows)

You cannot build, sign, or submit an iOS app without macOS and Xcode. Options,
best first for your situation:

1. **Make the GitHub repo public and use GitHub Actions macOS runners.** Free
   minutes for public repos. Cheapest real option, and the repo has no secrets in
   it (verified: `.env.local` is gitignored and history is clean). Downside: your
   code is public, which for this project is arguably a feature.
2. **Used Mac mini (M1 or M2), roughly $400 to $600.** Best experience by far.
   Local Xcode means you can actually debug iOS problems instead of guessing
   through CI logs. If you are serious about iOS, buy this.
3. **Codemagic or similar CI.** Free tier around 500 minutes/month, Capacitor
   support is good. Reasonable middle path.
4. **Rented cloud Mac (MacStadium, MacinCloud), $25 to $60/month.** Only worth it
   for a short burst.

Android has no equivalent constraint: Android Studio runs on your Windows machine
and the whole Android path is free apart from the $25.

---

## 6. The cheap shortcut worth considering first

**Android only, via a Trusted Web Activity, for $25 and about two sessions.**

A TWA ships your existing PWA as a Play Store app running in real Chrome, which
means **the service worker still works** and none of Phase 1 is required.
PWABuilder generates the package from `cragward.com`. You need `assetlinks.json`
at `cragward.com/.well-known/` (trivial via `public/`), the $25 account, and the
Phase 0 items (Play also wants a privacy policy, and account deletion is required
by Google's own data-deletion policy for apps with sign-in).

- **Cost:** $25 plus Phase 0 plus roughly two sessions
- **You get:** a real Play Store listing, an install button, credibility
- **You do not get:** iOS, durable offline storage, background GPS
- **Why it is smart:** it tests whether store presence changes anything, for about
  5% of the effort. If a Play listing moves no needle, that is strong evidence not
  to spend four months on the App Store.

Apple has no equivalent shortcut. iOS is where all the cost lives, and Apple
explicitly rejects thin web wrappers, which is exactly what makes Phase 1
mandatory there.

---

## 7. What I would actually do, in order

1. **Launch publicly.** `docs/launch-kit.md` is written and unshipped. 1 to 2
   sessions. Everything below is guesswork until this happens.
2. **Phase 0** regardless. Account deletion and a privacy policy are correct things
   to have the moment strangers sign up, native or not.
3. **Watch for a month.** T1 through T4, plus specifically: does any iPhone user
   report losing a downloaded area? That is gate (a) and it fires on its own.
4. **Phase 1** next, native or not, because it makes the PWA more durable offline
   and removes the biggest native unknown while it is still easy to debug.
5. **Then decide.** If store presence is what you want, take the section 6 Android
   shortcut and measure. If iOS users are losing offline data, do the full
   Capacitor build, because at that point the evidence has spoken.

Phases 0 and 1 are useful whether or not you ever open Xcode. That is not a
coincidence, it is how the sequence was chosen: nothing before the decision point
is wasted if the answer turns out to be no.
