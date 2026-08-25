# FieldSync: Field Service Operations Platform

**Status**: Production  
**Built by**: Lee Marcum, independently, at Hardluck Industries (my own controls and field-service firm)  
**Deployed at**: Irrigation Central — regional agricultural irrigation service company, running a copy in production  
**Shipping since**: March 2026  
**Scale**: 17 active accounts in daily use, across four permission tiers (farmer / tech / office / manager)  
**Constraint**: Half the service routes have no LTE coverage. Offline-first was not optional.  
**Stack**: React (web), Flutter (mobile), Firebase (backend), Offline-first sync

---

## The Problem

Field service runs on paper, and the paper drowns whoever manages it — which for years was me. Every field tech did their daily work — routing, repairs, customer signatures, time tracking — and at end of day it all lived on paper. A tech would hand in a clipboard, the office would spend 45 minutes hand-keying data into the system. On heavy weeks, that was six hours of admin per tech. It was a bottleneck, it was error-prone, and it meant technicians couldn't see what they'd accomplished because the data lived in the office, not in their hands.

The constraint: half the service routes have no LTE coverage. Whatever solution I built had to work completely offline, then sync when connectivity returned.

---

## Why I built it

I built FieldSync at Hardluck Industries, my own controls and field-service company — for my own operation, on my own time, on my own infrastructure. It was not commissioned by anyone.

I could either complain about the paperwork and wait for "someone" to fix it, or fix it myself. I picked option 2 because I understood the problem from both sides — I'd been a field tech for fifteen years and I was running the office side of a service business. Most software people building field service tools are building for an audience they don't live with. I was building for myself.

Later I took the service manager role at Irrigation Central and brought FieldSync with me as a tool to run my own desk. It spread from there. It is now the system their service department runs on.

---

## Architecture

### Three-layer design

| Layer | What it does | Tech | Why |
|---|---|---|---|
| **Mobile (field)** | Capture data offline: routes, repairs, signatures, photos, time tracking | Flutter + local SQLite | Tech works in dead zones. Sync when there's signal. Data loss is career-ending so local-first, never cloud-first. |
| **Web (office)** | Dashboard, dispatch, reporting, integration with legacy systems | React + real-time Firestore subscriptions | Managers need live data to make decisions. Dashboard shows truck locations, what each tech did today, where bottlenecks form. |
| **Backend** | Real-time sync, offline conflict resolution, reporting pipeline | Firebase (Firestore + Realtime Database) | No DevOps overhead. Real-time means a manager sees a repair marked complete 30 seconds after the tech marks it, not hours later. Offline sync means the mobile app never loses data even if it crashes mid-sync. |

### The offline-first bet

This is the design decision everything hinges on. Most field service apps are "cloud-first with offline fallback" — they try to use the cloud and gracefully degrade offline. I inverted it.

**Mobile app flow:**
1. Tech starts a route with no signal
2. App works 100% locally (SQLite on device)
3. Tech completes repairs, takes photos, gets customer signature — all local
4. Tech returns to a coverage area (or at end of day)
5. App syncs — uploads everything to Firebase, downloads any new routes, resolves conflicts (rare — same route can't be assigned twice)
6. If the phone crashes during sync, the local DB is untouched, sync resumes next time

**Why this matters:** a tech who loses connectivity doesn't lose their day's work. They keep working, and sync catches up. That's not a nice-to-have, that's the entire product viability.

### Conflict resolution

"What if the office dispatches a new route to a tech who's offline, and the tech creates a route for themselves?" 

Rare in practice (routes are assigned, not created by techs), but handled: last-write-wins at the tech ID + timestamp level. Tech offline? Their local writes are timestamped, sync compares to server, server has the truth. If there's actual contention (both sides wrote to the same repair record), the app surfaces a conflict and the tech resolves it. Hasn't happened in production yet.

---

## The rollout: the 80-year-old shop manager

Here's what wasn't in the happy-path version of this story:

Day one, every tech in the field got a tablet with FieldSync. Most of them were happy — one less clipboard. But the 80-year-old shop manager, who'd been running the shop for 30+ years, hated it. To him, it wasn't a tool. It was a threat. Every report coming in digitally was one more thing he couldn't physically hold, file, and verify the way he always had.

**Why my usual persuasion didn't work:** I tried explaining features. I showed him efficiency numbers. It landed nowhere. He didn't care that the app was faster. He cared that his system — paper, his filing cabinets, his 30-year-old ritual — was being replaced by something he didn't understand.

**What actually worked:** I asked him how he needed the information to come out the other end. Turned out he didn't care about the techs' workflow at all. He cared about one thing: a daily summary report at end of shift, in the format he'd been using for 40 years, so he could still see at a glance what every truck did that day. And he needed the paper trail to exist if anyone ever audited him.

So I built him a daily summary view that printed at end of shift. Same format. Same columns. Same filing system. The data came from the app now instead of hand-written notes, but the output was identical.

He never became an evangelist for the app. But he stopped fighting it. And some months later, he asked me to put FieldSync on his own tablet so he could see live status of trucks, and to put a live dashboard on the breakroom TV.

The lesson: adoption failures aren't usually about the tech. They're about someone protecting something that matters to them that the tech appears to destroy. When you ship the thing that makes them feel like their way of doing it still matters, adoption flips.

---

## What it ships with

### Mobile (Flutter)
- Route management (view assigned routes, navigate, details)
- Work logging (start/stop work, log tasks)
- Customer capture (signature, payment method, notes, photos)
- Time tracking (breaks, lunch, travel time)
- Parts & equipment catalog (scan barcodes, one-tap access)
- Offline queue (see what's waiting to sync, manually retry if needed)
- Sync status (when was last sync, is sync in progress, storage used)

### Web (React)
- Live dispatch board (drag-and-drop route assignment, see all techs in real-time)
- Daily summaries (for the shop manager — literally a printable report, no software required)
- Reporting (tech productivity, average repair time, route efficiency, customer satisfaction)
- Integration hooks (we can push data to QuickBooks, Salesforce, whatever the office is already using)
- User management (add techs, set permissions, rotate passwords)

### Mobile metrics dashboard
Every tech sees:
- Their personal productivity (tickets completed, avg time per ticket, customer ratings)
- How they compare to peers (anonymized — "you're 8% faster than average on inspections")
- Their earnings (if incentive-based)
- The team's daily goal and progress toward it

Gamification wasn't intentional, but it became the reason techs started using the app on their own time to check stats.

---

## What it cost

- **Firebase lock-in.** This architecture is deeply coupled to Firestore's real-time subscriptions and offline persistence. Migrating to another backend would be a rewrite. I knew that tradeoff and made it anyway because the real-time + offline combo is the hard part, and Firebase solves both. If that changes (Firestore prices skyrocket, Firebase shuts down — unlikely but possible), the migration is a project.

- **Complexity in sync.** Offline-first is simpler than cloud-first for reliability, but more complex for consistency. Every edge case (network glitch mid-sync, duplicate routes, partial failures) has to be handled explicitly. Testing offline scenarios is harder than testing online.

- **Mobile app platform maintenance.** Flutter is great but it's still a platform. iOS and Android updates sometimes break things. We have to maintain both, and every fix needs testing on both. That tax is real.

---

## What it enabled

**Operator autonomy.** Before FieldSync, a tech's day was structured by the office's rate of paper processing. After FieldSync, a tech's day is structured by their own work. If they want to know what they've accomplished, they check the app, not the office bulletin board. That shift in autonomy changed how people related to the work.

**Live decision-making.** The manager (me) used to make dispatch decisions at 6 AM based on yesterday's manual estimates. Now I make them mid-day off live data — which routes are backed up, which tech is running ahead, who has capacity. Dispatch stopped being a guess made before the day started.

**Operational transparency.** Every stakeholder can see the same data: techs see their productivity, managers see team utilization, office staff see sync status. Before FieldSync, each person was operating on partial information and hunches. Now it's all visible.

---

## Why this matters for hiring managers

This is the project I'd showcase if you want to understand how I think about shipped work:

1. **Listened to users instead of prescribing.** Most field service software is designed by people who've never done field service. I'd been doing it for 15 years. When I hit resistance, I asked what the resistance was protecting, instead of overriding it.

2. **Owned the technical and operational surface.** I built the software, but I also managed the rollout, trained the first users, debugged the first failures with someone on the phone. That's the FDE job in miniature.

3. **Shipped incomplete instead of waiting for perfect.** The first version didn't have reporting. It had routes, work logging, and sync. That was enough to take the paper out of the loop. Reporting came later. Perfect feature set shipping in six months loses to good feature set shipping in three weeks.

4. **Iterated on live feedback.** The 80-year-old shop manager story isn't a "we overcame resistance" anecdote. It's a story about recognizing that my solution created a problem for someone I needed to be on my side, and shipping the small thing that solved his problem. That's the difference between a tool that gets deployed and a tool that gets adopted.

---

## Current state

- **17 active accounts in daily use**, across four permission tiers (farmer / tech / office / manager)
- **In production since March 2026**, across the service department's trucks
- **Offline-first held up in the field** — the sync design was the whole reason this was viable on routes with no LTE
- **Active feature development** (users ask for things, we ship them)
- **Live integrations** with parts inventory, customer database, and billing system
- **v2 in testing** — monolith refactored into 30+ modules behind a feature flag, zero-downtime cutover

---

## Open source / IP

FieldSync is mine. I built it at my own company, before and independently of my employment at Irrigation Central, who run a copy under my permission. The source stays private — that's my call, not a client's. But the patterns here (offline-first mobile + real-time web, conflict resolution at the device level, sync state as a first-class concept) are architecture patterns I'd deploy again. The tech (Firebase, Flutter, React) is all standard. The thinking is the reusable part.

---

**Built by:** Lee Marcum, at Hardluck Industries  
**Owned by:** Lee Marcum  
**First deployed:** March 2026  
**Running in production at:** Irrigation Central  
**Status:** Actively maintained, feature development ongoing
