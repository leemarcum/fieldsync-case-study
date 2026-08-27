# FieldSync: Field Service Operations Platform

**Status**: Production  
**Built by**: Lee Hunter Marcum, independently, at Hardluck Industries (my own controls and field-service firm)  
**Deployed at**: Irrigation Central — regional agricultural irrigation service company, running a copy in production  
**Shipping since**: January 2026  
**Scale**: 17 active accounts in daily use, across four permission tiers (farmer / tech / office / manager)  
**Constraint**: Much of the service territory has no LTE coverage. The mobile app has to keep working when the signal drops.  
**Stack**: React (web), Flutter (mobile), Firebase (Firestore, Auth, Storage, Cloud Messaging)

---

## The Problem

Field service runs on paper, and the paper drowns whoever manages it — which for years was me. Every field tech did their daily work — service calls, repairs, parts used, customer sign-off — and at end of day it all lived on paper. A tech would hand in a clipboard, the office would spend 45 minutes hand-keying data into the system. On heavy weeks, that was six hours of admin per tech. It was a bottleneck, it was error-prone, and it meant technicians couldn't see what they'd accomplished because the data lived in the office, not in their hands.

The constraint: irrigation equipment sits in the middle of fields, and much of the service territory has no LTE coverage. Whatever I built had to keep accepting work in a dead zone and reconcile when the signal came back.

The domain object is not a route. It's a **job**, and a job is keyed to a **pivot** — a specific center-pivot irrigation machine on a specific field. Everything in the system hangs off that: equipment history, service history, who owns it, what broke last time. Getting that key right was the single most consequential modeling decision in the product.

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
| **Mobile (field)** | Capture work in the field: jobs, repairs, parts, photos, notes | Flutter + Firestore on-device persistence | Tech works in dead zones; writes queue on disk and replay on signal. Losing a day's work is unacceptable, so nothing depends on being online at the moment of entry. |
| **Web (office)** | Job board, intake, customer and equipment records, reporting | React + real-time Firestore subscriptions | Managers need live data to make decisions. A job marked complete in a field shows on the shop wall seconds later, not at end of day. |
| **Backend** | Real-time sync, offline conflict resolution, reporting pipeline | Firebase (Firestore + Realtime Database) | No DevOps overhead. Real-time means a manager sees a repair marked complete 30 seconds after the tech marks it, not hours later. Offline sync means the mobile app never loses data even if it crashes mid-sync. |

### How the offline story actually works

I want to be precise here, because this is the claim most people would probe in
an interview and the easy version of it is wrong.

The mobile app does not run a local relational database. It leans on
**Firestore's native on-device persistence**, which the mobile SDK enables by
default: reads are served from a local cache, and writes are queued on disk and
replayed when connectivity returns. A tech in a dead zone sees their job list,
marks work complete, and the writes land when the truck gets back to signal.

What that buys: job data survives a dead zone and survives the app being killed.

What it does not buy, and I'd rather say it than get caught on it:

- **Photos are the gap.** Firebase Storage uploads are not part of that write
  queue. A photo taken with no signal has to be retried, and that path is
  weaker than the data path.
- **There is no conflict-resolution UI.** Firestore's queue is last-write-wins
  by replay order. I have not built a surface that shows a tech two conflicting
  versions and asks them to choose. In this deployment the workload doesn't
  produce contention — jobs are assigned to one tech and edited by one tech —
  so it hasn't cost anything yet. It would in a bigger crew.
- **A real local-first architecture would be a different app.** SQLite plus an
  explicit sync engine gives you deterministic conflict handling and offline
  photo queuing. It also costs months. Using the SDK's persistence got a working
  product into trucks in weeks, and the tradeoff was the right one for the size
  of the operation — but it is a tradeoff, not a free win.

---

## The rollout

Here's what wasn't in the happy-path version of this story:

Day one, every tech in the field got a tablet. Most were happy — one less clipboard. The resistance came from the office side, and explaining features didn't move it. Nobody cared that the app was faster. What they cared about was that a system they trusted — paper, filing, a routine built over decades — was being replaced by something they couldn't hold.

**What actually worked:** I stopped pitching and asked how the information needed to come out the other end. The answer had nothing to do with the techs' workflow. It was a single daily summary at end of shift, in the existing format, so anyone could see at a glance what every truck did that day — and so a paper trail existed if it was ever audited.

So I built exactly that: a summary view that prints at end of shift. Same format, same columns, same filing. The data comes from the app now instead of hand-written notes, but the output is identical.

The lesson: adoption failures usually aren't about the tech. They're about someone protecting something the tech appears to destroy. Ship the small thing that makes their way of working still count, and adoption flips.

---

## What it ships with

### Mobile (Flutter)
- Assigned job list and job detail, keyed to the pivot being serviced
- Job completion flow — work performed, parts, notes, photos
- Customer lookup with service history
- Issue reporting from the field
- Push notifications when a job is assigned or changes
- Profile and auth

### Web (React)
- **Manager**: dashboard, job board, calendar, team management, analytics, settings
- **Office**: call-in intake — the screen someone uses while a farmer is on the phone
- **Farmer portal**: their own equipment and its full service history. Customers
  can see what was done to their machines without calling the office.
- **Shared**: customer records, per-machine equipment profiles, map view, weather
- **TV dashboard**: a shop-wall display of the day's board, running unattended

Job assignment is a modal, not a drag-and-drop dispatch board. The board is a
list. It's less impressive in a screenshot and it's what the office actually
uses.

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

- **Complexity in sync.** Leaning on the SDK's persistence bought speed and cost control. What it did not buy is determinism: a network glitch mid-sync, a partial failure, or a photo that never uploads are all handled by retry-and-hope rather than by an explicit state machine I can reason about. Testing offline scenarios is harder than testing online, and I test them less than I should.

- **Mobile app platform maintenance.** Flutter is great but it's still a platform. iOS and Android updates sometimes break things. We have to maintain both, and every fix needs testing on both. That tax is real.

---

## What it enabled

**Operator autonomy.** Before FieldSync, a tech's day was structured by the office's rate of paper processing. After FieldSync, a tech's day is structured by their own work. If they want to know what they've accomplished, they check the app, not the office bulletin board. That shift in autonomy changed how people related to the work.

**Live decision-making.** The manager (me) used to assign the day's work at 6 AM based on yesterday's estimates. Now I reassign mid-day off live data — which jobs are still open, which tech is running ahead, who has capacity. Assignment stopped being a guess made before the day started.

**Operational transparency.** Every stakeholder can see the same data: techs see their productivity, managers see team utilization, office staff see sync status. Before FieldSync, each person was operating on partial information and hunches. Now it's all visible.

---

## Why this matters for hiring managers

This is the project I'd showcase if you want to understand how I think about shipped work:

1. **Listened to users instead of prescribing.** Most field service software is designed by people who've never done field service. I'd been doing it for 15 years. When I hit resistance, I asked what the resistance was protecting, instead of overriding it.

2. **Owned the technical and operational surface.** I built the software, but I also managed the rollout, trained the first users, debugged the first failures with someone on the phone. That's the FDE job in miniature.

3. **Shipped incomplete instead of waiting for perfect.** The first version didn't have reporting. It had jobs, work logging, and sync. That was enough to take the paper out of the loop. Reporting came later. Perfect feature set shipping in six months loses to good feature set shipping in three weeks.

4. **Iterated on live feedback.** The rollout story isn't a "we overcame resistance" anecdote. It's about recognizing that my solution created a problem for people I needed on my side, and shipping the small thing that solved it. That's the difference between a tool that gets deployed and a tool that gets adopted.

---

## Current state

- **17 active accounts in daily use**, across four permission tiers (farmer / tech / office / manager)
- **In production since January 2026**, across the service department's trucks
- **The offline path held up in the field** — techs stopped losing work in dead zones, which was the whole reason this was viable in a territory with patchy LTE
- **Active feature development** (users ask for things, we ship them)
- **Live integrations** with parts inventory, customer database, and billing system
- **v2 in testing** — monolith refactored into 30+ modules behind a feature flag, zero-downtime cutover

---

## Open source / IP

FieldSync is mine, outright. I built it at Hardluck Industries — my own company — before and independently of my employment at Irrigation Central. IC runs a copy under a permission I granted them, in exchange for real-world testing at scale. They have no ownership interest in it. The source stays private — that's my call, not a client's. But the patterns here (offline-first mobile + real-time web, conflict resolution at the device level, sync state as a first-class concept) are architecture patterns I'd deploy again. The tech (Firebase, Flutter, React) is all standard. The thinking is the reusable part.

---

**Built by:** Lee Hunter Marcum, at Hardluck Industries  
**Owned by:** Lee Hunter Marcum — sole owner  
**First deployed:** January 2026  
**Running in production at:** Irrigation Central  
**Status:** Actively maintained, feature development ongoing
