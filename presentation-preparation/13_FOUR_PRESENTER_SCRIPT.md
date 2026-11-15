# 13 — Four-presenter script (about 18 minutes + questions)

> Follows the 14-slide deck `docs/final/SafeTrail_final_presentation.pptx` and the
> live site https://safetrail-v0bh.onrender.com. Replace **P1–P4** with your
> names. One laptop, one person driving at a time. Numbers are the verified ones
> from the rest of this pack.

| Presenter | Part | Slides / screen | Time |
|---|---|---|---|
| **P1** | Opening, problem, what it does, architecture | slides 1–4 | 0:00–3:00 |
| **P2** | The data structures and the results | slides 5–7 | 3:00–6:30 |
| **P3** | Scale, correctness, privacy; live demo A (tracking → alert → incident → dispatch) | slides 8–11, browser | 6:30–12:30 |
| **P4** | Live demo B (history, evidence, Data Structures Lab); syllabus, limitations, close; hosts Q&A | browser, slides 12–14 | 12:30–17:30 |

If you get only **10 minutes**: P1 slides 1–2 and 4 (1:30), P2 slides 5 and 7 (2:30), P3 demo A only (3:30), P4 the Lab spatial experiment and slides 13–14 (2:30).

---

## Before the presentation

**Tonight (everyone)**
- Fill in the `[fill in]` fields (names, roll numbers, who did what) on the report
  cover (`docs/final/PROJECT_REPORT.md` → rebuild the PDF) and in
  `docs/final/INDIVIDUAL_CONTRIBUTION.md`. Write only what is true.
- Each presenter: read your part below aloud twice, and your questions in
  `11_VIVA_QUESTION_BANK.md` (see "Q&A ownership" at the end).
- P1: sign in once on the live site with the admin password (Render Dashboard →
  **safetrail** → **Environment** → `SAFETRAIL_ADMIN_PASSWORD`, copy icon).
  Never put the password on a slide or in a group chat.

**Tomorrow, 5 minutes before (P1 sets up, P3 checks)**
1. Open https://safetrail-v0bh.onrender.com — it may take 15–60 s to wake.
2. Sign in as `admin`. Press **Reset** (top bar) so the world starts at `T+00:00:00`.
3. Set the speed selector to **10×**. Do **not** press Run yet. Stay on **Overview**.
4. Open the deck in presenter mode on slide 1.
5. Spare tabs: https://adivishall.github.io/safetrail/ (static dashboard, no sign-in).
6. If the laptop has the repo: a terminal ready with `make app` as the offline fallback.

---

## P1 — Opening and context (slides 1–4, 3 minutes)

**Slide 1 — Title.**
"Good morning. We are [P1], [P2], [P3] and [P4], and our Data Structures project
is SafeTrail — a geofencing and incident-response system for tourist safety,
built on data structures we wrote ourselves in C++17. We'll show it live on the
web, explain the structures inside it, and show how we proved they're correct."

**Slide 2 — The problem.**
"In the hills around Shillong, cliffs, rivers and closed trails are where people
get hurt, and that is exactly where phones lose signal. Help is slow when nobody
knows who is where. A geofencing system has to answer one question for every GPS
position: which hazard zones is this person in? The naive answer checks every
zone, which is O(n) for every single position. With thousands of zones and many
people updating every second, that scan *is* the whole cost. That is the
data-structures problem at the heart of this project."

**Slide 3 — What it does.**
"Tourists opt in; nobody can track them without consent. Every position is
checked against hazard zones, and because GPS is only accurate to some metres, we
treat a position as a circle, not a point. When someone's state changes —
entering a restricted zone, say — that becomes an alert; related alerts become one
incident; the nearest responder is found by road distance and routed. We also
notice when a tour group splits, keep working when a phone goes offline, and keep
a tamper-evident history."

**Slide 4 — Architecture.**
"There are three layers. At the bottom is the engine: the spatial indexes, the
geometry and the evaluator. On top of that, the platform: users, consent, alerts,
incidents, groups, responders, history and offline sync. On top, a single-threaded
HTTP server we wrote, serving a web console in plain JavaScript. No database, no
map service, no outside libraries — the hazard zones and the 144,090-junction road
network are real OpenStreetMap data, and the people in the demo are simulated and
clearly marked SIM."

**Hand-off:** "[P2] will now take you through the data structures that make this fast."

---

## P2 — The data structures and the results (slides 5–7, 3½ minutes)

**Slide 5 — The core structures.**
"The key question is a range query: which zones' bounding boxes overlap a small
box around the person? We built three answers to it and kept a fourth as the
judge.
- **Brute force** checks every box. It is slow, but obviously correct, so we keep
  it forever as the *oracle* every fast structure is compared against.
- A **quadtree** divides the map into four quadrants, again and again, and skips
  any quadrant the query box doesn't touch.
- An **R-tree** groups the zones themselves into rectangles that hug the data —
  the rectangles can overlap, but no zone ever has to straddle a split. We build
  it with **STR bulk loading**: sort by longitude, cut into slices, sort each
  slice by latitude, pack into nodes. The R-tree is the index the live system uses.
- For **time**, zones can be switched on and off. An **AVL interval tree**, where
  every node also remembers the latest end time below it, finds which rules were
  in force at any moment; and a **persistent quadtree** keeps every past version
  of the zones by copying only the path that changes."

**Slide 6 — Supporting structures.**
"Around that core: a **binary heap** — the frontier of Dijkstra and A*, and the
order in which operators see alerts; **union-find** to group nearby alerts into
one incident and to detect when a tour group has split; an **open-addressing hash
table** for users and sessions; a **timing wheel** that escalates an alert nobody
acknowledged within two minutes, checking one slot per tick instead of every
alert; a **ring buffer** of each person's last 64 positions; a **k-d tree** to
snap a responder to the nearest road junction; and a **Merkle tree** so the event
history can be proven untampered."

**Slide 7 — Results.**
"We measured all of this against brute force. With 100,000 synthetic zones packed
into one district, the R-tree answers about **224 times faster** than the linear
scan, and the quadtree about **33 times** — with identical answers. Why only 224
and not more? Because about 98 zones genuinely overlap each query there, and no
index can skip a real answer. When we keep the density constant, so only about
one zone overlaps each query, the speedups grow to roughly 550× and 1,000×. STR
packing made the R-tree about 6 times faster than building it by insertion, and
A* settles about 75 % fewer junctions than Dijkstra. These are measurements on
one laptop — the R-tree ratio moved between sessions, so we treat about 100× as
the floor."

**Hand-off:** "Speed means nothing if the answer is wrong — [P3] will show how we
know it's right, and then show it working."

---

## P3 — Scale, correctness, privacy, and live demo A (slides 8–11, 6 minutes)

**Slide 8 — Multi-user.** (30 s)
"Through the whole platform — validation, ordering, geometry, alerts — one GPS fix
costs about 3 microseconds, and that stays flat from 10 users to 5,000: about
300,000 fixes a second on one core, roughly 7 KB per person. The same benchmark
caught a real bug: alert bookkeeping was quadratic until we indexed alerts per user."

**Slide 9 — Correctness.** (45 s)
"Every fast structure has a slow oracle. We fired about 55,000 random, deliberately
nasty queries at each index — identical boxes, zero-size boxes, the poles, the
date line — and required exactly brute force's answer. After every insert and
delete we check the structure's invariants. Then we did mutation testing: we
injected 28 realistic bugs, one at a time, and the tests caught all 28. In total
51 test files and 12,166 checks, with identical output on macOS and Linux. That
process found ten real bugs in code that was already passing its tests."

**Slide 10 — Privacy.** (30 s)
"Tracking is opt-in, and nobody else — not even an administrator — can switch it
on. A tourist can stop at any time; history expires and can be erased; every time
someone looks at a person's location it's recorded in an audit log; responders see
a person only while assigned to them."

**Slide 11 — Live demo.** Switch to the browser (already signed in, on Overview).

| Do | Say |
|---|---|
| Point at the Overview: KPI strip, map, scenario panel. | "This is the operations console, live on the internet. Every number on this page comes from the running server." |
| Press **Run** (speed already 10×). Click **Live Monitoring** in the sidebar. | "We're starting a scripted scenario. These tourists are simulated, but every position goes through the real engine." |
| When markers appear, click **SIM · Ravi (viewpoint)** on the map or in the Tracked users list. | "For each person: their position, how accurate the GPS is, the nearest hazards, and how many fixes were accepted, duplicated or late." |
| Watch Ravi's status chip (≈ 35–40 s after Run): amber *approaching* → *uncertain* → red **inside restricted**. Then press **Pause**. | "He's walking toward a rockfall closure. First 'approaching', then 'uncertain' — his GPS circle crosses the boundary — and only after three agreeing readings, 15 metres inside, does the system confirm the entry. That is hysteresis: it stops GPS noise from creating false alarms." |
| Click **Incidents** → the row **SIM · Ravi (viewpoint)**, severity 5. | "The alerts were grouped into one incident with union-find. The recommended responder came from one Dijkstra search on the real road network: Demo Medical Unit A, 1.54 km by road." |
| Click **Acknowledge**, then **Assign**. | "Assigning routes the responder with A*. It found the same shortest path but settled 772 junctions instead of the 5,557 Dijkstra needs." (Point at the route on the map.) |

**If something goes wrong:** missed the moment → the incident still exists, go to
Incidents. Scenario says "finished" → fine, all incidents remain. Site
unreachable → static dashboard tab, or `make app` locally.

**Hand-off:** "[P4] will show you how we can look back in time, and the data
structures running live in our Lab."

---

## P4 — Live demo B, syllabus, limitations, close (5 minutes + Q&A)

**Live demo B** (3 minutes)

| Do | Say |
|---|---|
| Click **Investigation**. Drag the time slider to about `T+00:06:00`, press **Query**. | "This answers: what did the system *know* at that moment? Positions come from a binary search on each person's history; the zones in force come from the persistent quadtree and the interval tree." |
| Scroll to *Event log and evidence*; click **Verify** on any row. | "Every event is a leaf of a Merkle tree. The browser recomputes the root from a few sibling hashes — 'verified' — so nobody has to trust our server." |
| Click **Data Structures Lab** → *Brute force · Quadtree · R-tree · Geohash*. Drag a box on the canvas, then press **Play**. | "This runs our real C++ structures on the server. Teal boxes are nodes the search went into, red dashed ones were skipped entirely, and the table shows every index returned zero mismatches against brute force." |
| (If time) *AVL interval tree* → preset *Zig-zag* → **Run**, step with ▶. | "Each insert rebalances with rotations, so the height stays logarithmic." |

**Slide 12 — Syllabus map.** (40 s)
"From the syllabus we use arrays and ring buffers, trees and recursion, binary
search trees and AVL rotations, augmented trees, hashing with collision handling,
heaps and priority queues, graphs and adjacency lists, Dijkstra and A*, union-find,
binary search, and complexity analysis with real measurement. Beyond it:
persistence, Merkle proofs, Lamport clocks and computational geometry."

**Slide 13 — Limitations and future.** (40 s)
"To be honest about the limits: the people are simulated; the server keeps
everything in memory, and our free host sleeps when idle and starts fresh on every
restart; the real OpenStreetMap hazard polygons are thin, so 'uncertain' is often
the honest answer; and our benchmarks are from one laptop. Next steps: persistent
storage, testing on real GPS traces, a phone app that runs the same evaluator
offline, and a stronger password hash."

**Slide 14 — Close.** (20 s)
"Thank you. The live system is at safetrail-v0bh.onrender.com, and the code, tests,
benchmarks, report and this deck are all in our repository. We're happy to take
questions — or show any part of it live."

**P4 hosts questions:** repeat the question, then hand it to its owner below.

---

## Q&A ownership

| Owner | Topics | Questions in `11_VIVA_QUESTION_BANK.md` |
|---|---|---|
| **P1** | the project, architecture, frontend/backend, security, deployment | Q1–Q8, Q91–Q93, Q97–Q105 |
| **P2** | quadtree, R-tree, interval tree, persistence, union-find, complexity, benchmarks | Q9–Q51, Q69–Q82 |
| **P3** | graphs and routing, geometry, hysteresis, duplicates and ordering, testing | Q52–Q68, Q83–Q90, Q94–Q96 |
| **P4** | Lab, scenarios, Merkle, Lamport, triage and escalation, limitations, future | Q106–Q115, and 06_DATA_STRUCTURES_LAB.md |

**Everyone must be able to answer** (★ in the bank): why not an array (Q9), why not
a hash table (Q10), why both quadtree and R-tree (Q26), what hysteresis is (Q96),
how you know it's correct (Q83), and what happens if 100,000 zones overlap (Q70).
