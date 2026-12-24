# Work Log

A plain-language, running record of every change made to the project, newest
first. Each entry says **what** changed, **why**, and the **impact** — so you can
follow the project's history without reading diffs.

Format: `### YYYY-MM-DD — short title` then What / Why / Impact.

### 2026-12-23 — Exam Guard: made demo-ready for the January 8–9 faculty review (exam-guard repo, branch demo-jan-2027)

**What:**
- **Audit.** I compared `main` and `stm32-migration` and checked what Demo mode already covered. Gaps: the simulation
  used random numbers (no two runs alike), and there was no phone, no trusted device, and no way to show a receiver
  failing or a device going out of range.
- **Repeatable Demo mode.** Every simulated value now comes from a fixed seed, and movement and events are timed from
  the start of the demo. Three runs gave the same devices, the same 28-page report and the same 78.6 % S2
  availability.
- **New demo content:**
  - a phone (Galaxy S23);
  - an invigilator's phone that is trusted during the demo and removed from the trusted list afterwards;
  - two presenter buttons: "Switch S2 off (30 s)" and "Tracked device out of range (15 s)".
- **Report wording.** It now says "Receiver node" instead of "ESP32 node", since the boards may be ESP32 or STM32.
- **Small usability fix.** "Stop tracking" goes back to the device list.
- **Automatic checks.**
  - The whole 16-step demo now runs in a real browser automatically, including calibration, exam, alerts and report
    downloads.
  - A second script opens the downloaded PDF and Excel and checks what is inside them: exam details, receivers and
    S2's drop-out, device categories, the trusted phone, alerts and their acknowledgement, row estimates with
    confidence, calibration, and DEMO labels.
- **Documents.**
  - `docs/DEMO_RUNBOOK.md`: laptop set-up, 10-minute preparation, a 12-minute script with the expected screens,
    serial-connection recovery, reports, and limitations.
  - `docs/HARDWARE_BRINGUP_CHECKLIST.md`.
  - `docs/DEMO_READINESS.md`: test results and genuine blockers.
  - The teammate zip is refreshed.

**Why:** The user must demonstrate Exam Guard to the faculty guide on 8 or 9 January 2027 and asked for a reliable,
repeatable demonstration without pretending simulated data came from real boards.

**Impact:**
- **All tests pass.**
  - JS 141, Python 48 (the Excel/PDF test now actually runs), STM32 firmware logic 595, relay 64, STM32 dashboard
    bridge 19.
  - The full demo ran 3 times in a row: 36 of 36 checks each time, and the report check 38 of 38 each time.
- **Honest result.** With simulated readings from three boards, calibration validation says row accuracy is 60–70 %.
  So every row estimate stays at Low confidence and no bench is ever named; the runbook presents this as it is.
- **Blockers.**
  - The STM32 boards are still untested on hardware.
  - Real-room accuracy is unmeasured.
  - Wi-Fi on STM32 needs extra modules.
  - There is no UWB hardware.
- Committed and pushed on branch `demo-jan-2027` (adivishall/ExamGuard).

---

### 2026-12-20 — SafeTrail demo video (video-output/, kept outside git)

**What:** A finished demo video and everything behind it, in `video-output/`:

- `project-demo.mp4` (also saved as `safetrail-demo.mp4`): 3:24, 1920 × 1080 at
  30 fps, H.264 video with AAC audio, 41 MB. It goes through the project in 15
  scenes: the problem, the overview map, the C++ engine settings, Ravi entering
  the rockfall closure (approaching, uncertain, inside), alert ranking, incident
  merging, dispatch (1.53 km by road; A* settled 759 junctions where Dijkstra
  needs 5,534), Tenzin's offline phone syncing back, Investigation with a Merkle
  proof check, the Data Structures Lab, and the committed benchmarks.
- `captions.srt` (125 captions, also burned into the video), `video-script.md`
  (narration with timestamps and what is on screen) and
  `video-production-notes.md` (how it was made, what was edited, where each
  number comes from, the checks, and limitations).
- `project-assets/`: title and end cards, backdrop, cursor, music, narration
  audio, two stills, and the pipeline. `pipeline/make_video.sh` rebuilds the
  whole video from scratch.

**Why:** The team asked for a professional demo video in the same editing style
as the VerifyOnce reference and the earlier ExoScope and Exam Guard videos, with
compulsory captions.

**Impact:** No project code or data changed. The video was recorded on a
separate local copy of SafeTrail (built in a scratch folder, run on
127.0.0.1:8091 with throwaway passwords that were deleted afterwards), not on
the public Render site. `video-output/` is listed in `.git/info/exclude`, so git
ignores it.

The narrated numbers were read off the screen during recording. The repository
docs quote 1.54 km, 772 and 5,557 for the same incident; those values appear
later in the walkthrough, after more alerts join, so the video uses the values
on screen at that moment. Every tourist is marked as simulated. The benchmark
figures are the committed results from one laptop, and the video says so.

Known limits: the voice is the built-in macOS voice Samantha, and two waits for
the simulated clock are fast-forwarded with a short blur. The whole export was
reviewed frame by frame before delivery.

### 2026-12-19 — Exam Guard: ESP32 → STM32 (NUCLEO-WB55RG) migration (exam-guard repo, branch stm32-migration)

**What:**
- **Audit.** I checked the whole system first.
  - Most of the "intelligence" runs in the dashboard, not on the boards: distance filters, the five-row localisation,
    alerts, sessions and reports.
  - The three ESP32 boards talk to each other through BLE advertising, not ESP-NOW.
  - No STM32 board was named anywhere, and there was no UWB firmware.
- **Board.** You chose the NUCLEO-WB55RG. Its STM32WB55RG chip has a built-in Bluetooth radio but no Wi-Fi.
- **Safety first.** I made a checkpoint tag `pre-stm32-2026-12-19` and a branch `stm32-migration`, and moved the
  ESP32 firmware to `firmware/legacy-esp32/`. It still compiles there, so you can roll back.
- **STM32 firmware** in `firmware/stm32/`:
  - A faithful port of the ESP32 logic: same commands, same JSON messages, same detection rules (checked identical by
    the tests), and the same BLE relay packets, so ESP32 and STM32 boards can be mixed.
  - Settings kept in flash as a versioned record, so saving them often does not wear the flash out.
  - A driver for an add-on Wi-Fi module (ESP-AT firmware), which the STM32 needs for Wi-Fi scanning.
  - The Device-Information read (`INFO`) rebuilt on ST's Bluetooth stack.
  - A board layer built on ST's own example code, with pins taken from ST's board files.
  - Three ready-to-flash images: M1 (main) and S1/S2 (secondary receivers).
- **Dashboard.** Small changes only:
  - It recognises ST's USB port.
  - It shows the platform and what the board reports it can do.
  - It asks the board for its status after connecting. An STM32 does not restart when the port opens, so it would
    otherwise never say which firmware it runs.
  - Wording now says "board" instead of "ESP32" where it is about the user's board.
- **Documentation.** `docs/STM32_MIGRATION.md` covers the inventory, hardware details, pin map, wiring, power, bill
  of materials, protocol, how settings move over, build and flashing steps, the test plan and known limits.

**Why:** The user asked for a complete migration of the Exam Guard hardware and firmware to STM32, keeping every
feature, without invented hardware details or claimed hardware tests.

**Impact:**
- **Build.** All three images compile for the STM32WB55RG with 0 errors and 0 warnings: 62 KB of 512 KB flash and
  77 KB of 192 KB RAM.
- **Tests.**
  - The firmware logic passes 595 checks on the Mac.
  - The real dashboard, connected to the firmware running as a simulator, passes 19 of 19 checks: scan, tracking,
    satellites, Wi-Fi, exam and PDF report.
  - The existing suites still pass: JS 141, Python 39, relay 64.
- **Not tested on a real STM32 board,** because none was available. The hardware checklist is in section 15 of the
  migration doc.
- Wi-Fi needs one extra module per node.
- Committed and pushed on the `stm32-migration` branch (`51d7d7b`, adivishall/ExamGuard), together with tag `pre-stm32-2026-12-19`. `main` and the teammate zip are unchanged.

---

### 2026-12-18 — Exam Guard: demo video in the style of the reference walkthrough (exam-guard repo, video-output/)

**What:** I made a 3 min 23 s demo video of the real Exam Guard dashboard, in the editing style of the user's reference
video. It is saved in `exam-guard/video-output/`.
- **Analysis.** I studied the reference first: its frames, cuts, audio spectrum and loudness. It has a navy title
  card, the browser window on a bright wallpaper, smooth zooms, a big cursor, a voiceover with no music, and
  word-by-word captions in a black box at the bottom centre.
- **Recording.** I recorded the app in Demo mode with Playwright and Chrome, at 2880 × 1620 and about 26 fps. The
  script clicked through every feature: connect, scan, suspicious devices, device list, Find & Track (rings, very
  near, details panel, graphs), classroom plan and uncertainty, calibration, receivers, Wi-Fi hotspot detection,
  Alert Centre, WhatsApp/SMS settings, exam start/end and summary, and the PDF report. It also logged cursor, clicks
  and zoom targets.
- **Narration and edit.** The narration is 19 short segments read by the macOS Samantha voice. The edit was built
  in Python and FFmpeg: camera zooms, a drawn cursor, word-by-word captions, title and end cards, and voice levelled
  to −16 LUFS.
- **Files.** `project-demo.mp4` (also as `exam-guard-demo.mp4`), `video-script.md`, `video-production-notes.md`,
  `captions.srt`, and `project-assets/` (cards, wallpaper, cursor, narration, and the recording/editing tools).

**Why:** The user asked for a demo video that matches their reference video. The brief said: run the real app,
caption it, and be accurate about what is simulated.

**Impact:**
- The video decodes cleanly (H.264 High 1080p30, AAC). I checked a frame every 2 s: zooms, captions and cards are
  right.
- **Honesty.** It says throughout that the data is simulated. The narration and end card say the firmware hasn't
  been tested on physical boards. Distances are called estimates. Nothing is claimed to be sent by WhatsApp/SMS.
- **Limits.**
  - Chrome's native "end exam?" confirm box can't be captured headlessly.
  - The voice is synthetic.
  - I couldn't listen to the audio myself.
- The app wasn't changed. Nothing was committed (`video-output/` is untracked), as the brief asked.

---

### 2026-12-18 — Exam Guard: Demo mode looked almost empty on a new laptop (exam-guard repo)

**What:** I opened the teammate zip as a new laptop would: fresh browser, nothing saved. Then I tested every page in
Demo mode.
- **The problem.** With no classroom saved, the demo showed one board, an empty classroom plan and "No classroom
  layout" everywhere. My earlier tests ran in a browser that already had a classroom saved, so they looked much
  fuller.
- **Sample classroom.** On a laptop with no classroom saved, Demo mode now adds a clearly named "Demo classroom
  (sample)": five rows, the main board M1 and two satellites S1 and S2. It is deleted when the demo stops or the page
  is reopened. It is never added when a real classroom exists, so a real report can't pick it up by accident.
- **Try Demo mode button.** The Overview has a new "Try Demo mode" button when no ESP32 is connected. Before, the
  demo button was hidden inside Find & Track.
- **START-HERE** now explains Demo mode. It also says how to tell an old copy (tabs across the top, opens on
  "Distance") from the new one (left menu, opens on Overview).

**Why:** The user said that on a friend's laptop "i cant see much changes" and asked me to check every feature.

**Impact:**
- Checked on a fresh copy in Demo mode, with no errors:
  - Overview, the finder, the bottom panel, trust, details, back and resume
  - Devices: search, sort and categories
  - Receivers (3 of 3 online) and the Classroom plan with devices on it
  - Alerts and Acknowledge
  - Starting an exam, and ending it with the confirm step
  - The Reports PDF preview with all 16 sheets
  - Notifications, Diagnostics and the theme setting
  - Stopping the demo, which removes the sample classroom
- Tests: 141 JavaScript tests pass. 39 Python tests pass; the Excel test was skipped because its Python package
  isn't installed in the project's environment.
- The teammate zip is rebuilt.
- Committed and pushed to GitHub (adivishall/ExamGuard, main) as `bf54a31`. I also pointed the git remote at the repo's
  new address.
- The friend may simply have opened an old ExamGuard.html. START-HERE now says how to check.

---

### 2026-12-09 — Exam Guard: complete interface redesign (exam-guard repo)

**What:** I rebuilt the dashboard's look and navigation. The code that finds, places and reports devices was not
touched, and neither was the firmware.
- **Layout.** A left menu has Overview, Find & Track, Devices, Classroom, Receivers, Alerts, Examinations and
  Reports, with Notifications, Settings and Diagnostics below. The header shows the running exam, the classroom, a
  clock and the status of each board. Phones get a bottom bar and a slide-out menu.
- **Themes.** Dark and light themes are built on one set of colour tokens, with emerald / amber / red / cyan / grey
  for status. Status is always shown with words or an icon, not colour alone. A reduce-motion option is included.
  The icons are custom SVG drawn inside the page, so there are no emoji and nothing loads from the internet.
- **Overview (opens first).**
  - The exam card.
  - Quick controls that press the real buttons: Start/End exam, Start/Stop scan, Connect.
  - Ten counters you can click; each opens Devices already filtered.
  - A live activity feed whose items open the device or page they are about.
  - The classroom plan.
- **Find & Track** is a full-screen finder.
  - The distance is shown in large numbers.
  - Rings pulse once per real reading. The screen states are searching / signal found / getting closer / very near
    (the background turns green) / out of range.
  - The location shows only what the localisation validated; otherwise it reads "LOCATION UNAVAILABLE".
  - A bottom panel has three heights (peek / half / full). Drag it, click it or use the arrow keys. It holds the
    details, two signal graphs and the actions: View classroom, Signal history, Mark trusted, Stop tracking, Details.
- **Devices.** Category icons, category chips with counts, a search box and sorting.
- **Receivers.** One card per board with its real status. The connection, scanning and LCD panels moved here.
- **Alerts.** Filters: Open / Critical / Warning / Info / Resolved / All, with counts. Each alert has Find, Plan and
  Acknowledge buttons.
- **Reports** is now its own page.
- **Classroom.** Markers glide only when a real position update moves them.
- **Docs.** `docs/REDESIGN.md` lists every earlier feature and where it lives now.
- **Backups.** Tag `pre-redesign-2026-12-09` and `dist/exam-guard-live.pre-redesign.html`.

**Why:** The user asked for a complete premium redesign: AirTag-style precision finding and an exam-security
command centre. The brief required keeping every feature and showing no fake statuses, measurements or locations.

**Impact:**
- All tests pass: 141 JavaScript, 48 Python, and 64 checks in the firmware relay test.
- In Chrome in Demo mode I checked every page at desktop (1440 px) and phone (375 px) width, in dark and light
  themes. I also tested the finder states, the bottom panel (drag, click, keyboard), the alert filters and
  Acknowledge, counters that open filtered Devices, the theme and motion settings, and the mobile menu.
- Fixed while testing:
  - The finder's "Quality" field read "[object Object]".
  - On phones the bottom panel was hidden behind the tab bar.
  - On mid-size screens the header was crowded.
- Updated: README, HANDOVER (§15d), START-HERE (new page names) and the teammate zip.
- Not tested with the real boards. Committed and pushed to GitHub (adivishall/ExamGuard, main) as `8364ec8`; the
  branch `redesign/premium-ui` and tag `pre-redesign-2026-12-09` are pushed too.

---

### 2026-12-09 — Exam Guard: Classroom Live showed no devices after the last fix (exam-guard repo)

**What:** The previous fix made the plan show only "potentially suspicious" devices by default. In the user's room
no device was flagged as suspicious: the earlier screenshot had only orange "other" devices (phones and laptops), no
red ones. So after that update the plan showed nothing.
- The default is now **All** again. **Potentially suspicious** is still a button.
- The in-room filter stays: a board must have heard the device in the last 15 s, at −85 dBm or stronger.
- The badges stay: devices heard by only one board are still one numbered badge.
- When nothing is drawn, the line under the plan now turns amber and says why devices were left out.
- I also checked that reading times use the laptop's clock, so the 15 s window cannot hide devices by mistake.

**Why:** The user reported "after this update its showing absolutuly no devices".

**Impact:**
- In demo mode the default view shows all 8 devices. 141 tests pass.
- The README, HANDOVER, START-HERE and the teammate zip are updated.
- Not yet checked with the real boards. Committed and pushed to GitHub (adivishall/ExamGuard, main) as `ac7ebca`.

---

### 2026-12-09 — Exam Guard: Classroom Live showed far too many devices, bunched round the boards (exam-guard repo)

**What:**
- The user's screenshot from the real boards (M1 and S1) showed about 25 devices. Most were bunched around the two boards, far more than were actually in the room.
- **Why there were so many:**
  1. The firmware flags every Apple, Samsung, Google or Xiaomi advertiser. That includes phones, laptops and Find My broadcasts.
  2. Phones change their Bluetooth address every few minutes, and each old address stayed on the plan for 45 s.
  3. Devices in the corridor or the next room were drawn too.
  4. A device heard by only one board was drawn as its own dot fanned out around that board.
- **Fix:**
  - By default the plan shows only potentially suspicious devices (earbuds, headsets, smartwatches, wearables) and the tracked device. **All** shows phones, laptops and unrecognised devices too.
  - In every view, a device is drawn only if a board heard it in the last 15 s with a signal of at least −85 dBm.
  - Devices heard by only one board are now one numbered badge next to that board. Hovering over it lists them.
  - A line under the plan says how many devices were left out, and why.
- README, HANDOVER, START-HERE and the teammate zip are updated.

**Why:** The user said it was "showing wayyy too many devices than actually present and they all look very clustered".

**Impact:**
- In demo mode the plan shows 5 suspicious devices, and the note says 3 others are hidden. "All" shows all 8.
- 1 new test was added for the in-room rule; 141 Node tests pass.
- −85 dBm is a starting value, not measured in your room yet. If a device inside the room is left out, or one next door is shown, it can be changed (`LIVE_PRESENCE` in `live/classroom.js`).
- The numbered badge has not been seen on screen: in the demo every device is heard by more than one board.
- Not checked with the real boards. Committed and pushed to GitHub (adivishall/ExamGuard, main) as `4ab4be2`.

---

### 2026-12-09 — Exam Guard: Nodes tab showed two main ESP32s (N1 and M1) (exam-guard repo)

**What:**
- The user's screenshot of the Nodes tab showed two main boards: *N1, online* and *M1, offline*.
- **Cause:** the board sends a few lines (boot text, LCD lines) before it says its own ID. The dashboard counted those lines under a guessed ID, M1.
  - The boards are still on firmware 1.5, so their real ID is N1. The guess therefore became a second, offline main board.
- **Fix:**
  - The dashboard now waits for the board's real ID before listing it.
  - If the main board's ID changes, the dashboard renames the existing entry instead of adding a new one.
- **Nodes tab wording:**
  - "Node 1 (main, USB)" is now "Main ESP32 (USB)", and "secondary" is now "Satellite".
  - A new amber note appears when the boards still use the old names (N1, N2 …). It explains that uploading firmware 1.6 renames them to M1, S1, S2.
- **Demo mode:** it now takes the main board's ID from the saved floor plan.
- HANDOVER §15c and the teammate zip are updated.

**Why:** The user reported that the dashboard was "showing 2 main ESP32".

**Impact:**
- In demo mode only one main board is listed, including after its ID is changed. All 140 Node tests pass.
- The boards in the screenshot run firmware 1.5. They need 1.6 uploaded to get the M1 / S1 / S2 names.
- The third board on the plan (R3) has never been heard. It is either not powered, not set up as a satellite, or out of range.
- Committed and pushed to GitHub (adivishall/ExamGuard, main) as `780e4d9`.

---

### 2026-12-09 — Exam Guard: boards named M1 and S1, S2 …, and the missing satellite fixed (exam-guard repo)

**What:**
- **New names (firmware 1.6).**
  - The main ESP32, the one on USB to the laptop, is now **M1**. Satellites are **S1, S2, S3 …**.
  - The BOOT button and `ROLE SATELLITE` give a new satellite the next free S number.
  - The board accepts only M + number as the main board's ID, and only S + number as a satellite's.
- **Old IDs convert by themselves.**
  - On its first 1.6 start, a board renames itself: N1/R1 becomes M1, N2 becomes S1, N3 becomes S2.
  - A 1.6 main board also renames any older satellite it hears.
  - The dashboard updates the saved floor plans and their calibration the first time a 1.6 main board connects. A backup of the old plans is kept in the browser.
- **The missing satellite.** I found three causes and fixed each one:
  1. **Two satellites set up together could take the same ID.** The dashboard then showed them as one board. Now, when two satellites share an ID, one of them moves to the next free number within a few seconds.
  2. **A satellite whose ID wasn't on the floor plan appeared nowhere on the plan.** It now appears under the room as **"Not on the plan: S2"** (in amber) on both Classroom Live and Classroom Setup. In Setup you can click it to place it.
  3. **A satellite only appeared after it had reported a device.** The main board already lists every satellite it hears every 2 seconds, and the dashboard now uses that list.
- **Docs.** README, HANDOVER §15c and START-HERE now explain the new names, and START-HERE's troubleshooting has a new entry for this. The teammate zip (`dist/ExamGuard.zip`) has been rebuilt.

**Why:** The teammate asked for the main ESP32 to be named with M, the satellites with S plus a number, and for every board to show in Classroom Live and Setup, because one satellite was missing.

**Impact:**
- The firmware compiles (53% of flash, no warnings in our code).
- Tests:
  - 6 new tests for the ID rules and the plan conversion.
  - 140 Node tests, 48 Python tests and 64 relay checks pass.
- In demo mode:
  - "R1" and "N7" were refused as IDs.
  - "m1" and "s5" were accepted and stored as M1 and S5.
  - Positions still work.
  - The "Not on the plan" strip appears, and clicking it places the board.
- **Not tested on real boards yet.** The automatic rename (old IDs and duplicate IDs) needs checking with the teammate's boards. Every board needs the new 1.6 firmware uploaded.
- Committed and pushed to GitHub (adivishall/ExamGuard, main) as `e0b6563`. Restore point: git tag `pre-board-ids-2026-12-09` (local only).

---

### 2026-12-09 — Exam Guard: devices shown at their estimated position, not next to the nearest board (exam-guard repo)

**What:**
- On the Classroom Live floor plan, every detected device used to be drawn next to whichever ESP32 heard it loudest, unless the room had been calibrated.
- Now each device is placed at an estimated position. The estimate combines the signal from every board on the plan that heard it.
- Each device has an uncertainty circle. Click a dot or a table row to see it.
- The table shows the position in metres and the two most likely bench groups, with percentages.
- A group is named only when it is at least 60% likely.
- A device heard by only one board still appears next to that board, with the reason.
- The tracked device uses the same estimate when no calibration matches, so it also reaches the session record and the reports.

**Why:** The user asked for the actual location in the classroom instead of "nearest board".

**Impact:**
- In simulation, the median error is about 1.5 m with 3 boards and 1.2 m with 4. The uncertainty circle contains the true position about 85–90% of the time.
- In the demo, 7 of 8 devices were inside their circle, with errors of 0.1–1.6 m.
- This is still an estimate: Bluetooth signal strength cannot pin down an exact seat. Exact positions (±0.3 m) need UWB anchors.
- 7 new tests were added, including a check that every script in the built dashboard parses. A name clash in the first version broke the page, and the old tests had not caught it.
- Totals: 134 Node tests and 48 Python tests pass.
- Not yet tried with the real boards.
- Committed and pushed to GitHub (adivishall/exam-guard, main) as `fd0b555`.

---

### 2026-12-09 — Exam Guard: professional PDF report and 16-sheet Excel workbook (exam-guard repo)

**What:** The report system was rebuilt so one recorded session produces a formal PDF report and a matching Excel
workbook, both made inside the browser with no internet. A backup of the previous version was saved first
(`dist/backup-before-report-2026-12-09.zip`).

- **One source of figures.** A new module (`live/reportdata.js`) turns a session into a single report model:
  device list (D001…), counts, rows, nodes, alerts, notifications and timeline. The PDF, the Excel file, the JSON and
  the CSVs all read from it, so their numbers always agree.
- **PDF report.** A small PDF writer was added (`live/pdf.js`), plus the layout (`live/reportpdf.js`).
  - Contents: cover, contents page, and 11 numbered sections from the executive summary to the conclusion, plus an appendix.
  - Every page has a header, a footer and "Page n of N". The file has bookmarks.
  - Charts: categories, signal stability, alerts over time and node contribution. The floor plan is drawn from the recorded layout.
  - Colours: navy, emerald, amber and red.
- **Excel workbook.** Exactly 16 named sheets, from Executive Summary to Methodology & Data Dictionary.
  - Every sheet has frozen headers, filters, colour rules, charts and print settings.
  - An empty table says "No records available".
  - The data dictionary is generated automatically from every column.
- **Reports screen.** Pick a session and see a quick preview of it.
  - Optional settings: a date range, the institution name, and five include/exclude options.
  - The PDF can be previewed before downloading. Excel, JSON and per-sheet CSV downloads are also available, with a status line.
  - The old session CSV/JSON exports are still there.
- **Honesty rules built in.**
  - Every value is labelled Measured / Calculated / Estimated / Inferred / Manually entered / Unavailable.
  - Missing values show "—", never 0.
  - Names and manufacturers are never made up.
  - Unclear positions are not put in a row and their coordinates are left out. A stale position is shown with its time.
  - BLE distances are left out without a calibrated model. BLE and UWB are kept apart.
  - A message counts as "Delivered" only if the provider confirmed it.
  - Phone numbers are masked and names cut to initials.
  - Devices are counted once each, however often they were seen.
  - Demo sessions are marked DEMO everywhere.

**Why:** The task asked for a professional report in both formats that an examination office could file, without
inventing or overstating anything the hardware did not measure.

**Impact:**
- Tests: 21 new scenario tests, covering:
  - empty, single-device and five-row sessions;
  - missing names, unknown makers, BLE-only and UWB sessions;
  - no location, a node going offline, and alert levels;
  - failed notifications and very large histories;
  - the date range, serial numbers and matching figures across formats.
- Python checks now open both files with independent readers.
- Totals: 124 Node tests, 48 Python tests and 64 relay checks, all passing.
- The demo session's PDF (41 pages) was checked page by page as images. The workbook was opened in Excel for Mac.
- Not yet checked: Excel on Windows, and a report from a real hardware session.
- The detection, location, node and alert logic was not changed.
- Committed and pushed to GitHub (adivishall/exam-guard, main) as `6440e3a`.

---

### 2026-12-08 — Exam Guard 1.5: five rows, three nodes, smartwatches, Wi-Fi, alerts, WhatsApp/SMS (exam-guard repo)

**What:** The big upgrade spec was built on top of 1.4. Before starting, the working 1.4 was tagged
`v1.4-pre-upgrade` as a rollback point.

- **Five-row classroom.** Rows R1–R5 with benches and coordinates in metres.
  - Each calibration point records every node's signal for 10–40 s and keeps the median, spread and quality.
  - *Validate calibration* tests the points against each other. It decides whether the page may show only rows, or rows and benches.
  - A *Location accuracy test* stores the real error at known benches.
- **Three nodes.** N1 (main, on USB) and N2/N3 (on power banks).
  - Each sends a heartbeat every 2 s. The new Nodes tab shows online / stale / offline, packet loss and memory.
  - Every node's reading is kept separately, with the time it was measured.
  - N1 now also reports its own readings of every flagged device once a second, which the front rows needed.
- **Smartwatches** are sorted into confirmed / probable / generic wearable / unknown, with the evidence shown. A model name is never invented.
- **Wi-Fi.** Nodes can scan for access points and tell routers from phone hotspots.
  - Phones connected to Wi-Fi cannot be seen this way. They come only from a router's own client list.
  - The BLE loss during a Wi-Fi scan is measured.
- **Alerts.** A new Alert Centre covers detected, approaching, nearby, critical, disappeared, reappeared, moved, monitored group, node failure and new hotspot alerts.
  - Settings: thresholds, hysteresis, confirmation, cooldown and priorities.
  - A different buzzer pattern per alert type.
  - A response-time test.
- **WhatsApp/SMS (optional).** A small local service (`backend/notify_server.py`) holds the account keys in environment variables, never in the page.
  - It needs recorded consent per recipient and keeps a delivery history.
  - Detection works without it.
- **New screens and report.**
  - New tabs: Command Centre, Rows & Calibration, Nodes, Wi-Fi, Alert Centre, Notifications. A distance-ring radar is shown (no direction).
  - The Excel report goes from 9 to 21 sheets. Raw readings are kept apart from calculated estimates, and every row is marked Measured or DEMO.
- **Bugs fixed:**
  - Unnamed devices are no longer given made-up names.
  - A brand's company ID alone no longer marks a phone as suspicious.
  - Old relayed readings are no longer shown as live.
  - Several demo-mode errors are fixed.
  - The WhatsApp API version is updated to v23.0.
- **New docs:** `docs/HANDOVER.md` (the 18 handover points), `docs/HARDWARE.md` (GPIO, wiring, power, placement), and both as one PDF (`docs/ExamGuard_1.5_Handover.pdf`).

**Why:** The team asked for row-level localisation across a five-row room with three ESP32s, smartwatch and hotspot
detection, better alerts and optional phone notifications. The answers had to stay honest about what Bluetooth can and
cannot measure.

**Impact:**
- Firmware 1.5 compiles with no warnings (53% of flash). It needs the "Huge APP" partition setting, because Wi-Fi scanning makes it bigger.
- 114 Node tests, 48 Python tests and 64 packet checks pass.
- **Demo mode in the browser (simulated numbers only):**
  - Ten calibration points reached row-level validation.
  - The last accuracy test placed a phone at R3-B3 one row off (R4, Low confidence).
  - Simulated readings without noise land in the right row.
- **Not yet tested:** physical boards, a real classroom, and real WhatsApp/SMS sending.
- WhatsApp and Twilio prices were checked on the official pages. The Indian WhatsApp rate is in Meta's rate card and was not copied.
- The share zip, README and START-HERE are updated.
- Pushed to GitHub `main` as 17963a9, plus 7544731 (handover restore steps). The `v1.4-pre-upgrade` rollback tag was pushed too.

### 2026-12-08 — Exam Guard 1.4: only the main ESP32 on the laptop, renaming, "where is each device" (exam-guard repo)

**What:** Three problems reported after 1.3 were fixed:
- **IDs could not be changed.** The page redrew the board editor every half second, so a text box lost the cursor after
  one key. The "new ID" box was also wiped every half second. Both now keep what you type. Satellites can also be
  renamed from the dashboard (*Rename*): the main ESP32 sends the new ID to that satellite over Bluetooth, the satellite
  saves it, and the floor plan and calibration follow. *Set ID* renames the main board.
- **The site still needed every ESP32 on the laptop.** Setting a satellite up needed a USB cable and the Serial
  Monitor, and satellites were only heard while the main board scanned. Now the main ESP32 listens all the time. A board
  becomes a satellite without a laptop by holding its BOOT button for 3 s. It takes the next free ID (R2, R3 …) and its
  LED blinks that number. The USB "connect another receiver" button is now under *Advanced*.
- **It was hard to see what is where.** The Classroom Live map labels each board: a round marker for the main board on
  USB, a square for each satellite. Every detected device is drawn as a coloured dot next to the board that hears it
  loudest. A new *Where each device is* table lists each device's nearest board, where that board is in the room
  (*left wall, next to Group A*) and the signal at every board. *Place on plan* adds a heard satellite to the plan.
  The *Currently selected device* panel was also unreadable at laptop width (one letter per line); fixed.

**Why:** The team has one laptop and separate power banks, so the satellites have to send their data to the main ESP32
by themselves.

**Impact:**
- Firmware 1.4 compiles at 87% of flash, with no warnings.
- The relay packet format gains a CONFIG message for renaming; packet tests went from 38 to 47 checks, all passing.
- 81 Node and 31 Python tests pass.
- In demo mode in the browser: satellites appeared with no scan running, typing in the ID boxes kept the text,
  R4 → R5 rename updated the board list and the saved plan, and the map and table placed devices next to their nearest
  board.
- **Not yet run on real boards** (BOOT button, rename over Bluetooth and always-on listening). README, START-HERE and
  the share zip were updated. Nothing was committed or pushed.

### 2026-12-08 — Exam Guard 1.3: satellite ESP32s send readings over Bluetooth (exam-guard repo)

**What:** The two extra ESP32s no longer need a USB cable to the laptop.
- Each one is set once to *satellite* (`ID R2`, then `ROLE SATELLITE` in the Serial Monitor) and then runs on its own
  power, such as a power bank.
- A satellite scans for devices and broadcasts what it hears in its own Bluetooth advertisement.
- The main ESP32, still on USB, picks those broadcasts up while it scans or tracks and forwards them to the dashboard.
  It also broadcasts which device it is tracking, so the satellites report that one first.
- The dashboard shows the satellites as *relaying*, with their link strength. It uses their readings for bench-group
  location, and lists devices only a satellite can hear as *via R2*. Those can be tracked too.

**Why:** The team has three separate power sources, not three USB ports on one laptop. Version 1.2 assumed every ESP32
was plugged into the laptop.

**Impact:**
- Firmware 1.3 compiles at 86% of flash, with no warnings.
- The packet format is in `relay_proto.h`, with 38 checks that run on a PC.
- In demo mode the plan's receivers act as satellites. In the browser, a device only satellites could hear was tracked
  and placed in a group from their readings alone.
- 81 Node and 31 Python tests still pass.
- **Not yet run on real boards.** Satellites are heard only while the main board scans or tracks. README and
  START-HERE explain the setup, and the share zip was rebuilt.

### 2026-12-07 — Exam Guard: bench groups, device identification, Excel report (exam-guard folder, outside git)

**What:** Three features were added to Exam Guard (`~/Projects/exam-guard`), along with firmware 1.2:
- **Classroom bench groups.** A classroom plan editor (groups, benches, UWB anchors and BLE receivers you drag into
  place) and a *Classroom Live* tab. The live tab shows which group the tracked device is in. Locations come from UWB
  distances to 3–4 anchors, or from Bluetooth signal patterns recorded at extra ESP32 receivers. When the data is not
  good enough it says *ambiguous* or *unavailable*.
- **Better device identification.** Each device's brand, category and model are worked out from what it broadcasts. A
  *Retrieve Device Information* button reads the maker and model from the device itself; a serial number is read only
  when you tick that you are authorised. Names you type by hand are kept separate from the automatic result.
- **Excel report.** *DOWNLOAD EXAMINATION REPORT* writes a 9-sheet .xlsx with charts, filters, frozen headers and
  colour-coded statuses. It is written by the dashboard itself, offline, with no library. Any sheet can also be saved
  as CSV.

**Why:** The team's specification asked for all three. It also set firm rules: never invent a location or a phone
model, never treat a Bluetooth address as a serial number, and never mix demo data into a real report.

**Impact:**
- Tests: 81 Node tests and 31 Python tests pass, including the 24 existing backend tests.
- Firmware 1.2 compiles for the ESP32 at 85% of flash, with no warnings.
- The sample report opened in Microsoft Excel and Apple Numbers without repair prompts. Numbers only asked to
  substitute the Consolas font.
- In demo mode in the browser, these all worked: the plan editor, tracking with group placement, the Identify dialog
  with the information read, and the XLSX and CSV downloads.
- Three bugs were fixed along the way:
  - New anchors and receivers were stacked on one spot.
  - Group labels overlapped on small boxes.
  - The Identify dialog stayed on "Reading…" after the read finished.
- **Not tested on real hardware:** the multi-receiver and UWB parts still need 2 more ESP32s, or UWB anchors plus a
  gateway. With one ESP32 the dashboard says bench location is *NOT AVAILABLE*.
- README and START-HERE were updated.

### 2026-12-01 — SIH problem statement named in the VIT deck (kept outside git)

**What:** The VIT-format deck now says the project comes from Smart India
Hackathon 2025 problem statement SIH25002 (Ministry of Development of North
Eastern Region). This appears as a line on slide 1 under the project title, in
the footer of slide 2, and in slide 1's speaker notes. Adi's opening in the
presentation script says it too, as do his short version and cue card.

**Why:** The team asked for the deck to name the Smart India Hackathon problem
statement and its number.

**Impact:** No project code changed. The wording matches the README and the
course brief: only the number and the ministry are given, since the
statement's official title is not recorded in the repository. Both slides were
checked in the preview: the new lines fit on one line each, without overlap.
Adi's part grew to about 540 words, still about 4 minutes.

### 2026-12-01 — Project guide's name filled in (kept outside git)

**What:** Dr. Snehal Rathi is now named as the project guide in four places:
slide 1 of the VIT-format deck, the IEEE paper's acknowledgment, and the patent
draft's inventor table and signature table. The presentation script and the
complete guide were updated to match. Everything was rebuilt: the deck, the
paper (PDF and Overleaf zip), the patent (Word and PDF), and the script and
guide PDFs.

**Why:** The team gave the guide's name.

**Impact:** No project code changed. In the patent table, the guide's
nationality, department, e-mail and phone are still blank to fill in. The paper
names her with the institute only, since her department was not given. The
filled team pack holds the passwords, so it was not edited; its guide pages
still list the guide's name as a to-do.

### 2026-12-01 — VIT-format deck and presentation script (kept outside git)

**What:** Two files in `SafeTrail_Complete_Pack/`:

- `SafeTrail_DS_Presentation_VIT.pptx`, a 12-slide deck in the VIT course-project
  review format, built by `build_vit_deck.py`. It uses the team's LDM review deck
  as its template, keeping the VIT theme, logo, title slide and closing slide.
  Slide 1 now names the Data Structures course and SafeTrail, with a placeholder
  for the guide. Slides 2–11 were rebuilt for SafeTrail in the template's style:
  introduction, methodology, architecture, the data-structures core, program
  flow, technologies, syllabus concepts, concepts beyond the syllabus, final
  output and conclusion. Every slide has speaker notes.
- `SafeTrail_Presentation_Script.pdf` (13 pages), built by `build_script.py`. It
  follows the new deck in the team's LDM speaking order: Adi (slides 1–3, about
  4 minutes, spoken in full with stage directions), then Aarav (4–6), Aarnav
  (7–9) and Aaron (10–12, including the live demo). It also has set-up steps, a
  10-minute version, short answers to Adi's likely questions, who answers what,
  and cue cards.

**Why:** Adi opens the course-project presentation, three teammates follow, and
the presentation needs a deck in the VIT format.

**Impact:** No project code changed. A scan found no LDM text or images left in
the deck. Keynote's scripted export crashes on this macOS version, even on the
untouched LDM deck, so the slides were checked with a preview drawn in Chrome
from the deck's own shapes, using PowerPoint's Calibri font. The preview was
first calibrated against the LDM deck's real PDF. It found no text overflowing
its box, apart from one false positive that the original deck shares. The deck
stays out of git because its title slide carries the students' PRNs, phone
numbers and e-mails. Each part of the script was timed from its word count to
fit its slot.

### 2026-11-30 — Team pack without the paper and patent

**What:** The IEEE paper and the patent draft were removed from the owner's
filled copy of `SafeTrail_Team_Pack.pdf`, together with their two attachments
(the patent `.docx` and the paper's Overleaf zip). The pack is now 111 pages
and 10.5 MB: the guide, the project report, the technical reference and the
viva guide, with the slide deck attached. The contents page, the bookmarks and
the cover notes were updated to match. `build_team_pack.py` builds the same
layout. It now refuses to overwrite a pack whose password boxes are filled in,
and takes `--out` to build elsewhere.

**Why:** The team asked for the pack without the paper and the patent.

**Impact:** No project code changed. The page holding the four password boxes
was kept as it was; only the notes above the boxes were replaced. No password
was read, printed or copied during the edit. Checks after the edit: all four
boxes still filled, no text from the paper or patent left (including the
students' phone numbers), and the attachments gone from the file's bytes. The
pack, which holds the passwords, stays out of git. The guide inside it still
mentions in Part 12 that the drafts exist.

### 2026-11-30 — One-file team pack (kept outside git)

**What:** `SafeTrail_Complete_Pack/SafeTrail_Team_Pack.pdf` (152 pages,
22.7 MB), built by `build_team_pack.py`. It opens with a cover page, a contents
table and sharing notes, followed by six parts: the complete project guide
(including the website guide), the IEEE paper, the patent draft, the project
report, the technical reference and the viva guide. Bookmarks cover every part
and its sections. The editable patent `.docx`, the paper's Overleaf zip and the
slide deck are attached inside the PDF. The cover has four fillable password
boxes for the live site's accounts. They ship empty, and the owner types the
values into their own copy, so no password is written by any script or stored
in git.

**Why:** The team wanted everything in a single file to share.

**Impact:** No project code or tracked docs changed apart from this entry. Each
contents entry was checked against the page it points to, and each attachment
was checked to be byte-identical to its source. A filled test copy, using a
dummy value, confirmed that the boxes keep what is typed; the test copy was then
deleted. A scan of the repository and its full history found no live password:
`render.yaml` asks Render to generate the four values, `var/` (local generated
passwords) is ignored, and the only password-like strings are fixed dummy values
in the local test scripts `tools/api_e2e.py` and `tools/app_screenshots.py`. The
pack contains the students' phone numbers (from the patent form), and once
filled in it holds the passwords too. It is meant for the team only and stays
out of the repository.

### 2026-11-29 — Complete project guide and website guide (kept outside git)

**What:** Two PDFs in `SafeTrail_Complete_Pack/`, a folder listed in
`.git/info/exclude`. The first is `SafeTrail_Complete_Guide.pdf` (39 pages), with
every link, the project on one page, how a GPS fix is processed, a website
guide for every page and role, the static dashboard, all data structures,
results, testing, how to run it, deployment, a repository map, presentation and
viva material, the paper and patent status, limitations and a glossary. The
second is `SafeTrail_Website_Guide.pdf` (19 pages), which is the website part on
its own. Both are built from `SafeTrail_Complete_Guide.md` by `build_guide.py`,
which reuses `tools/build_pdfs.py` and the screenshots in `docs/final/images/`.

**Why:** The team asked for every detail of the project in one place: all links,
a PDF that explains the project, and a guide to the website.

**Impact:** No project code or tracked docs changed apart from this entry. All 36
links were opened on 2026-11-29 and returned HTTP 200, including the live site
on Render, Pages, Vercel, the repository, all 12 pull requests and the
deliverable files. Facts come from the existing docs and committed results; two
wrong details in the first draft (the console's page count, and the origin of the
standard-library rule) were corrected against the code and the docs. The guides
name the team and say where the passwords are stored, but contain no passwords,
which is why they stay out of the public repository.

### 2026-11-29 — IEEE paper and patent draft (kept outside git)

**What:** A conference paper in the IEEE format (LaTeX, 8 pages, 26 references,
8 figures, one results table) and a patent draft in the VIT IPR format (Word and
PDF, 33 pages, 23 figures with reference numerals, 20 claims). Both follow the
team's earlier ExoScope paper and patent: the same four authors and inventors and
the same layout. They live in `SafeTrail_Paper_and_Patent/`, which is listed in
`.git/info/exclude`, with the scripts that rebuild them: `make_figures.py`
(diagrams and charts from `bench/results/`), `build_patent.py` (the Word file)
and `check_overlap.py` (a rough similarity check).

**Why:** The team asked for an IEEE paper and a patent draft for SafeTrail. They
also asked that plagiarism and AI-writing scores be kept as low as honestly
possible.

**Impact:** No project code or tracked docs changed apart from this entry. Every
number was checked against `bench/results/` or the verified figures in
`docs/RESULTS.md`. The prose was rewritten in fresh wording, and no em dashes
remain. `check_overlap.py` counts the words that fall inside runs of 7 or more
words shared with the repo docs, the ExoScope documents or each other: 1.7% for
the paper (author names and the title) and 4.8% for the patent. In the patent,
most of that is the VIT form, the inventors' details and standard claim wording;
it is 2.8% after the form. These are proxies, not Turnitin or AI-detector
scores. Placeholders remain for the guide's name and details and for a patent
search. The draft notes for the IPR cell that the code and the live site are
already public.

### 2026-11-16 — Four-presenter script

**What:** `presentation-preparation/13_FOUR_PRESENTER_SCRIPT.md` splits the
14-slide deck and the live demo between four presenters: set-up steps for the
night before and the five minutes before, spoken text for each slide, the demo as
click-and-say tables with fallbacks, hand-off lines, a 10-minute cut, and which
presenter answers which viva questions. The master index links it.

**Why:** The project is presented by four people tomorrow.

**Impact:** Documentation only. Checked that morning: the live site, GitHub Pages
and Vercel all answered.

### 2026-11-06 — Presentation-preparation pack for the course viva

**What:** A new folder, `presentation-preparation/`, with thirteen documents
written from the code: a project overview with a glossary; every console page,
control and workflow traced from the click to the endpoint, the C++ function and
the data structure; a deep dive on every data structure (node layout,
operations, invariants, expected vs guaranteed bounds, diagrams, worked
examples); the GPS-fix pipeline end to end and every implemented algorithm; a
live demonstration script for the deployed site; the fifteen Lab experiments;
benchmarks (protocol, verified numbers, why speedups plateau, variation); testing
(oracles, differential tests, the 28 mutants, defects found); architecture with
diagrams; limitations with ready answers; 115 viva questions; spoken scripts from
30 seconds to 10 minutes; and a master index with a study order.

**Why:** To present and defend the project to the Data Structures course from
the actual implementation rather than from memory, with every claim traceable.

**Impact:** Documentation only; no application code changed. Every file path
and function name cited was checked to exist, and every benchmark figure against
`bench/results/`. Two points the pack makes explicit: the 100,000-zone headline
benchmarks use synthetic zones (the live system uses the 38 OpenStreetMap
zones), and the jurisdiction hierarchy, QR digital-ID verification, Kuhn's
matching and k-NN queries are tested library code that the console does not use.

### 2026-11-02 — The integrated application is public: Render free web service, public mode, live smoke test

**What:** SafeTrail's server now runs publicly at
https://safetrail-v0bh.onrender.com, a Render free web service in Singapore
built from the new `Dockerfile` (two Ubuntu 24.04 stages; the final image has
only the stripped server, the web console, the two OpenStreetMap files and the
benchmark CSVs, 148 MB, unprivileged user) through the Blueprint
`render.yaml`, redeployed automatically on every push to
`final/product-completion`. To make that safe, the server gained a public
mode (`--public`): it refuses to start unless the four account passwords come
from the host's secrets (Render generated them; none is in the repository or
the log), sets `Secure` cookies and HSTS, takes the visitor's address from
Cloudflare's `CF-Connecting-IP` only when the connection comes from the proxy,
rate-limits requests and sign-ins, and tells every visitor that the people are
simulated and that everything resets. Sign-in locks are now per address, per
account and address, and per account, so a wrong password locks only the
person typing it and a shared proxy address cannot lock everyone out. The
server reads `$PORT`, exits cleanly on SIGTERM, and starts in about 3 s under
the free instance's 0.1 CPU (36 s before: the world was built twice, and each
account's 120,000-iteration hash took seconds; public mode uses 10,000
iterations, which costs nothing against 256-bit random passwords). On the
live site, the top bar's Reset button slid under the user's name between 760
and about 1,050 px wide; fixed. The README now links the live application,
the static dashboard, the repository, the report, the technical reference, the
deck and the viva guide; the deployment guide, security review, demo script,
report, technical reference, limitations and deck describe the real
deployment and the new test counts (12,166 checks; 38 end to end).

**Why:** The project needed a working public application, not only a static
replay or a laptop demonstration, without paying for hosting and without
weakening security: behind a proxy every request looks like the proxy, so
the old per-address lock would have locked out all visitors at once, and the
old start-up printed generated passwords to the log.

**Impact:** Anyone can open the sign-in page; the owner holds the passwords
(Render Dashboard → safetrail → Environment). Checked on the live URL: 44 of
44 scripted checks without an account (HTTPS, headers, spoofing, access
control, CSRF, traversal, rate limits) and the full walkthrough signed in as
admin — 16 simulated tourists, 14 alerts of 7 kinds, an incident acknowledged
and assigned with its A* route, all 15 Lab experiments — with no failed
request. After 18 idle minutes the service had gone to sleep; the next
request woke it in 13.5 s into a fresh world, and the same checks passed
again after signing in. The free plan's limits are documented, not hidden:
it sleeps after 15 idle minutes, and every restart starts a fresh world, so
nothing on it is durable. GitHub Pages and Vercel still serve the static
dashboard, unchanged.

### 2026-11-01 — Pre-merge verification of PR #11: isolation, audit, input and server fixes; document QA

**What:** A full verification of PR #11 before merging. Code: a tourist now
sees only their own part of an incident they share with someone else (before,
they could read the other person's name, alert positions and timeline, and
work out their position from the centroid); responder positions and zone
detail are no longer shown to tourists; the user list, alert feed and incident
detail are now audited like the live map; unknown-username logins cost the
full 120,000-iteration key derivation (they ran 1 iteration, which let anyone
find valid usernames by timing); client numbers go through checked
conversions (a JSON `1e999` cast to `int` was undefined behaviour);
`PATCH /api/users/{id}` applies every field; the Data Structures Lab no
longer leaves a playback timer throwing forever after Play then Clear, and no
longer gets stuck after a refused request; the HTTP server cuts off a
request not complete 20 s after the connection opens, survives a handler
exception, and has a `--secure-cookies` switch. Build: sanitizer builds track
header dependencies and check `float-cast-overflow` on g++ as well. Documents:
the PDFs print at the intended sizes (Chrome had been shrinking two of them to
7.3 pt body text because of one over-wide table cell), carry page numbers and
bookmarks, keep escaped `|` inside table cells, and link to the repository
instead of dead relative paths; the deck says 30 end-to-end checks and that
the full application runs locally; a new `docs/final/DEPLOYMENT_GUIDE.md`
separates the public static dashboard, the local application, and what a
free public backend would need (a container was built and run locally, not
deployed).

**Why:** The PR was about to be reviewed for merging. Every claim in the
deliverables (isolation, "every read is audited", the login timing note,
the test counts) had to be true of the code, and Linux g++ had to be checked
on its own, not inferred from Apple clang.

**Impact:** 22 new or changed checks failed on the old code and pass now;
the slow-client check failed (connection held 45 s); UBSan aborted on the old
code. Suite: 51 test files, 12,137 checks; e2e 30 checks. A g++-only
`-Wshadow` error in a new test was caught in an Ubuntu 24.04 container before
pushing. Still personal and not in the repository: roll number, programme,
institution, guide, the declaration, and the declaration of assistance used.

### 2026-10-30 — Multi-user benchmark, API tests, final academic deliverables

**What:** Benchmark section 19 drives 1–5,000 independent users through the
platform's whole ingestion path under three update patterns (in order,
user-batched, noisy with injected duplicates and late fixes) and gates on the
counters. New tests: the API in process (roles, CSRF, throttling, session
expiry, responder visibility, path confinement), the HTTP parser, and
`tools/api_e2e.py`, which starts the server on a free port and drives it over
real HTTP (`make e2e`; also in `make validate` and the gcc CI job). Five
platform mutants joined the mutation check. `docs/final/` now holds the audit,
report, technical documentation, architecture, data-structures guide,
complexity reference, syllabus mapping, advanced concepts, testing and
benchmarks, security and privacy, limitations, viva Q&A, presentation and demo
scripts, contribution record, three PDFs, a 14-slide PowerPoint deck, and
figures and screenshots generated by `tools/make_figures.py`,
`tools/app_screenshots.py`, `tools/build_pdfs.py` and `tools/make_deck.js`.

**Why:** The brief asks for evidence at multi-user scale, security testing,
and complete academic material that states only what the code does.

**Impact:** The multi-user benchmark found a real bug: alert bookkeeping scanned
every alert ever raised on each state change, so a 5,000-user run was
quadratic. Alerts are now indexed per user, and the cost per fix is flat at
about 3 µs from 10 to 5,000 users. Suite: 51 test files, 12,066 checks; e2e 29
checks; mutation 28/28. Two honest limits found while preparing material: the
deck uses chart images drawn from the CSVs because Keynote renders native
pptxgenjs charts blank; and the tourist-facing screenshots needed full page
loads because the console caches the signed-in user across hash navigation.

### 2026-10-30 — Operations web app, HTTP server and Data Structures Lab

**What:** `safetrail_server` (`make app`) serves a no-build-step web console from
`web/app/`: Overview, Live Monitoring (Canvas map over the real OSM road network,
no tile service), Users, Groups, Hazard Zones (draw, edit, validity, GeoJSON
import, version history), Alerts (heap triage order), Incidents (acknowledge,
assign with A* route, resolve, greedy-vs-Hungarian batch plan), Responders,
Investigation (state at any past time; Merkle proofs re-verified in the browser
with WebCrypto), Analytics (live counters plus committed benchmark CSVs),
Data Structures Lab (15 experiments drawn from the real C++ structures),
Settings, and tourist / responder self-service pages. The server has PBKDF2
logins, hashed session tokens, CSRF header, login throttling, role checks,
audited location reads, and strict security headers.

**Why:** The brief asks for an operable product, not a replay page.

**Impact:** Verified in the browser: login, scenario run at 20x, incident
acknowledge and assignment with a 1.54 km road route (A* 772 junctions vs
Dijkstra 5,557), lab views, all 220 evidence entries verified client-side and a
forged one rejected. Not yet done: multi-user benchmark, API end-to-end test
script, docs/final deliverables, slides and PDF.

### 2026-10-30 — Platform layer: users, consent, multi-user tracking, alerts, incidents, groups, offline sync

**What:** A new layer, `src/app/`, turns the engine into a multi-user
application without re-implementing any of it. `app::Platform` holds user
accounts (admin, operator, responder, tourist), consent and tracking sessions,
one isolated engine state per tracked user, an ingestion boundary for GPS fixes
(duplicates dropped, out-of-order fixes recorded but not evaluated, jumps and
noisy fixes flagged, fixes without consent refused and not stored), alerts with
acknowledgement and escalation (the existing timer wheel + hash table, which
nothing ran before), triage order through the existing binary heap, incidents
with an operator workflow (acknowledge, assign, resolve), nearest responder by
road distance (Dijkstra) and the route by A*, greedy-vs-Hungarian batch
dispatch, groups with per-group cohesion monitors and a separation-duration
rule, zone create/edit/delete/validity/GeoJSON import with history in the
persistent index, an event log mirrored into a Merkle log, an access audit log,
retention and erasure, and offline phones that evaluate zones locally from an
index shipped as bytes, queue Lamport-stamped events and reconcile on
reconnect. `app::ScenarioRunner` drives scripted, clearly labelled simulated
people through the same entry point a phone would use (four stories plus a
combined walkthrough). Passwords are PBKDF2-HMAC-SHA256 on the project's own
SHA-256, checked against the RFC test vectors. Small changes to existing code:
`CohesionMonitor` gained read accessors for its current straggler and
fragmentation state; `ZoneStore::load_geojson` is now all-or-nothing (it used to
leave a half-loaded store when a later feature was invalid) and the same parser
is exposed for text uploads; `Reconciler` de-duplicates with the project's hash
map instead of scanning the whole timeline per event.

**Why:** The audit (`docs/final/AUDIT.md`) found no user model, no live
ingestion, and seven tested modules on no running path; group separation was
counted but never alerted, and its confirmation threshold was never read.

**Impact:** Three new test files (crypto vectors, multi-user isolation and the
ingestion boundary, every scenario end to end plus byte-identical determinism);
the suite is 49 files and passes. Two findings worth knowing: the real OSM
hazard polygons are mostly thin (rivers 25–40 m deep, the cliff about 23 m), so
with a 15 m entry margin a confirmed "inside" is rare and "uncertain" is the
honest answer near them; and a phone whose clock is slow judges a zone's
validity window on its own wrong clock.

### 2026-10-25 — Dashboard redesign: summary strip, honest legend, phone layout

**What:** The page template in `src/viz/html_export.cpp` (CSS, markup and a few
lines of its script) was reworked. A strip under the header shows the run's
headline numbers, read from the same `D.stats` and `D.equivalence` as the
counters panel: zones indexed, candidates per query, pruning, alerts →
incidents, metres saved by the Hungarian dispatch, and the live quadtree/R-tree
vs brute-force mismatch count. The legend now explains the tourist dots (clear,
uncertain, inside a zone) and the responder squares, and lists only the zone
kinds this run actually has. The side panel's eleven sections are cards; prose
is set in the system sans-serif and numbers stay monospaced. The bottom bar
keeps its controls in the same order with the same labels, adds a "frame n /
720" readout, larger hit targets, focus outlines and `aria-pressed` on the
three toggles. The page gained a viewport tag and a phone layout: the map
fills the width, the panel scrolls with the page instead of inside a 50vh box,
the benchmark table scrolls sideways inside its card, and the controls stay
pinned at the bottom. README's three dashboard images were regenerated with
`tools/screenshots.sh`.

**Why:** On a phone the old page had no viewport tag, so it rendered at desktop
width; at phone width the benchmark table and the control bar ran off the
screen, leaving `dispatch` unreachable. The legend showed "safe", which no zone
in the run uses, omitted "advisory", which 18 do, and never said what the dot
colours meant. On desktop the run's results were only reachable by scrolling a
long panel.

**Impact:** Presentation only. The embedded data block is byte-identical to
the verified production page (sha256 `37293065…`), so every number, the
benchmark rows and the incident ranking are unchanged; the engine, tests, CSVs,
Vercel and Pages configuration are untouched. The page's own hash changes, to
sha256 `270f8575…`, identical on macOS (Apple clang 17) and in the Amazon Linux
2023 container (GCC 11.5) through `tools/vercel_build.sh`, whose benchmark and
self-contained checks pass on both. Play/pause, the four index modes, accuracy
discs, dispatch, the slider, tapping a tourist, the in-page Merkle check and the
`#index=rtree&frame=400` deep link were exercised in the browser at desktop and
375 px phone width, with no console output and no request beyond the page.

### 2026-10-23 — Vercel production rebuilt from `main` and verified

**What:** Pull request #6 merged as `28f0e47`, so `main` now carries
`vercel.json`, `.vercelignore` and `tools/vercel_build.sh`. Vercel's Git
integration built production deployment `dpl_DY5q7MCWz6T6UpRN5WCgxt4sqm1Z` from
that commit (GCC 11.5, 2 cores, 38 s) and <https://safetrail-adivishall.vercel.app>
now serves it. DEPLOYMENT.md §2 ("Live") and the teacher link sheet record the
verified state.

**Why:** Until this merge the domain served the 20 October deployment of the
pre-fix dashboard, because every production build of `main` since the ranking
fix had failed on the missing script (previous entry). Verified rather than
assumed: the production page answers HTTP/2 200 with 1,611,681 bytes and sha256
`37293065…`, byte for byte the GitHub Pages file and an Apple clang build of the
same tree; its benchmark rows equal the committed `index_scaling.csv`; it makes
one network request and logs nothing; `#index=rtree&frame=400`, pause, the index
switch and the frame slider work; the sources, configuration and `build/` answer
404. The pull request's own preview had already built from `150c3ba` in 36 s.

**Impact:** Documentation only. Pushes to `main` now deploy to Vercel as well as
to GitHub Pages, from the same script; pull requests get sign-in-protected
previews. No paid feature, payment method, custom domain or trial is involved.

### 2026-10-23 — Vercel configuration brought up to date with `main`

**What:** Merged `main` (`980c2bd`: the incident-ranking fix and the
cross-platform CI gate) into the Vercel branch; WORKLOG keeps both sides'
entries, README and DEPLOYMENT.md merged without conflict. DEPLOYMENT.md §2
now records that the project's settings on vercel.com mirror `vercel.json`,
what happens on a branch without the build script, that no Ignored Build Step
is saved, and the 23 October rehearsal result. No change to `vercel.json`,
`.vercelignore` or `tools/vercel_build.sh`.

**Why:** Diagnosed from Vercel's own records, not inferred. The project's saved
Build Command is `sh tools/vercel_build.sh`, its Root Directory is the
repository root and its `commandForIgnoringBuildStep` is empty. Every Git build
of a branch without the script therefore fails with exit 127, "No such file or
directory": the previews of pull requests #7 and #8 (22 October) and the
production builds of `main` at `0fa61e2` and `980c2bd` (23 October, right after
those PRs merged). The production domain was still serving
`dpl_14HUP4Z3VwkStYdvV3ygsQDthycW`, built from `df1df0d` on 20 October, so
Vercel showed the pre-fix dashboard while GitHub Pages showed the fixed one. The
Ignored Build Step set from the dashboard on 22 October was never saved, which
is why it skipped nothing; with the script on `main` there is nothing to skip,
and the default behaviour is the right one.

**Impact:** Configuration and documentation only; the engine, tests, benchmarks
and the Pages workflow are untouched. `sh tools/vercel_build.sh` on the merged
tree gives sha256 `37293065…` both in an `amazonlinux:2023` container with GCC
11.5 (Vercel's image) and on a Mac with Apple clang 17 — the file GitHub Pages
serves from `980c2bd`. Merging this branch puts the script on `main`, so the
next push to `main` builds production.

### 2026-10-22 — CI gates the dashboard across operating systems

**What:** `.github/workflows/deploy.yml` gains a `cross-platform` job, and
`deploy` waits for it. The `macos` job now also runs `make dashboard
CXX=clang++`, prints the file's sha256 and uploads it as the `dashboard-macos`
artifact; the `build` job uploads the dashboard it assembled with g++ — the
file that becomes the site — as `dashboard-linux`; the new job downloads both,
prints both hashes and `cmp`s them, and fails the run when they differ, with
the count of differing bytes and the first differences (the page split at
commas, so its JSON summary reads line by line). The concurrency groups, the
informational `bench` job and `build`'s committed-files guard are unchanged.
DEPLOYMENT.md (diagram, gate table), TESTING §7, the cross-OS bullets in
ARCHITECTURE and RESULTS, the DEFECT_LOG pass 8 test cell and the three
presentation-kit sentences that said cross-OS determinism was not gated
(`03` determinism, `04` Q24 and Q40) now say what is gated and what is not.

**Why:** The previous entry's defect was found by comparing two builds by
hand, and every document said so: "across operating systems nothing is
gated". A comparison done by hand once is one that will not be done the next
time an unstable sort or a last-ulp difference creeps in, and the README's
determinism claim does not say "on one platform". The two files are compared
with each other, not against a recorded hash, because the dashboard embeds the
committed benchmark CSV: its hash changes every time `make bench` results are
committed, and a pinned hash would fail every such commit. The Linux side is
the file `build` publishes rather than a second Linux build, so the gate is a
statement about the live site. The comparison step was run locally under the
runner's `bash -eo pipefail` on an identical pair (exit 0) and a differing
pair (exit 1, with the diff). actionlint 1.7.12 with shellcheck 0.11.0 reports
nothing on the new lines; its ten pre-existing findings (SC2046 on the
unquoted `-j$(nproc)` and `-j$(sysctl -n hw.ncpu)`, SC2086 on `$args` in the
cmake job) are on untouched lines and are left as they are.

**Impact:** Nothing deploys unless the default dashboard run — 60 tourists for
2 hours over the OSM zones plus 400 synthetic ones — is byte-identical between
Apple clang/libc++ on macos-15 and g++/libstdc++ on ubuntu-24.04. The gate
proves that one run and no other input; the libm last-ulp question (TESTING
§7) did not show in it, and nothing exercises it separately. The deploy waits
for one more job, of a few seconds, after `build`; each run keeps two 1.6 MB
dashboard artifacts. No code changes, so no output changes. Verified on this
branch's pull-request run 39747408914: the `macos` job printed sha256
`37293065a4a30ba55d35109f18a44ce2b47ac57e3ada31f0d69dbe0096a73707` for the
Apple clang file, the gate printed the same hash for it and for the g++ file
and reported them identical, every job passed, and `deploy` was skipped as it
is on every pull request.

### 2026-10-22 — Cross-platform dashboard: incident ranking made a pure function of the incident set

**What:** `alert::outranks` in `include/safetrail/alert/correlator.hpp` defines
the order open incidents are ranked in — most people, then highest severity,
then the lower id (the incident opened first) — and `alert::rank_by_seriousness`
sorts by it. The simulator's dispatch (`src/sim/simulator.cpp`) and the
dashboard's incident cards (`src/viz/html_export.cpp`) both use it in place of
their own `std::sort` on (people, severity) alone. `sim::Simulator::roads()`
exposes the road graph read-only so a test can replay the dispatch. New test
`tests/alert/incident_ranking_test.cpp` (12 checks) and a new mutant in
`tools/mutation_check.py` that removes the tie-break and must be caught by it.
TESTING §7, ARCHITECTURE, RESULTS and the test-file count in the README and the
presentation kit updated; DEFECT_LOG pass 8 records the defect.

**Why:** `make dashboard` from commit `e091586` produced a page that was
byte-identical across Linux g++ builds (gcc 13 in CI, gcc 11.5 in a container;
sha256 `77a6f012c04cc8bbfd23f55f2714340878aebfc9e512eb7c1bec22d569401d73`) but
differed from the Apple clang 17 build in 163 bytes, all in the trailing JSON
summary: `greedy_m` / `optimal_m` (macOS 97811 / 97752, Linux 96571 / 96094),
the `incidents_top` cards and the `dispatch` lines. The 720 frames, the event
stream, the Merkle root and every coordinate matched, and `make determinism`
passed on both. Reproduced here first: an Amazon Linux 2023 container (g++
11.5, arm64) built the same commit to exactly the reported hash and numbers, so
the cause is the standard library, not the CPU or `libm`. Both call sites ranked
`open_incidents()` with `std::sort` and a comparator on (people, severity) only.
Of the run's 223 open incidents, 45 tie at (1 person, severity 4) and occupy
ranks 4–48, while the dispatch cap (`responders × 3 + 1` = 25) admits 22 of
them; which 22 was whatever the unstable sort left among equal elements, and
libc++ (Apple clang) and libstdc++ (g++) leave different orders. The two
33-person incidents (ids 0 and 9) tie the same way, which is why the top two
cards swapped. Confirmed on macOS alone before touching Linux: swapping the two
sorts for `std::stable_sort` changed the same fields and nothing else. This is
not a wrong answer from the engine — every admitted set is a valid "top 25" and
both plans are optimal for their own inputs — but a headline number ("saved by
Hungarian") that depended on which standard library compiled the engine, in a
project whose determinism claim is the point.

**Impact:** The ranking is now a strict total order, so every sort algorithm
yields the same sequence from any input order. The fixed tree's `make dashboard`
is byte-identical on macOS (Apple clang 17) and Linux (g++ 11.5): sha256
`37293065a4a30ba55d35109f18a44ce2b47ac57e3ada31f0d69dbe0096a73707`. The
reported totals change on every platform, because the tie-break now admits the
earliest-opened of the tied incidents: 126,971 m greedy and 125,742 m optimal
for the default dashboard run, from 97,811 / 97,752 (macOS) and 96,571 / 96,094
(Linux) before. No other output changes. `make validate` passed before and
after; the new mutant is killed. The `libm` last-ulp gap recorded in TESTING §7
is unchanged: it did not show in this run, and nothing gates it.

### 2026-10-20 — Vercel site live and verified

**What:** The dashboard is live at <https://safetrail-adivishall.vercel.app>
(project `safetrail`, personal Hobby team, deployment
`dpl_14HUP4Z3VwkStYdvV3ygsQDthycW`, built by Vercel from `df1df0d`). Anchored
the `.vercelignore` patterns to the repository root, ignored the `.env.local`
that `vercel link` writes, recorded the live URL and its checks in
`docs/DEPLOYMENT.md` and added the mirror to the teacher's link sheet. The
script's "no tracked file changed" check now leaves out `vercel.json`, which
Vercel's Git builds rewrite in the checkout before the build command runs; the
first Git-triggered preview failed on exactly that file.

**Why:** The first upload failed on Vercel with "tools/build/warnings.flags is
missing": the unanchored `build/` pattern also excluded `tools/build/`, where
the compiler flags live (a Git-clone deploy never sees `.vercelignore`). With the
pattern anchored the build passed on Vercel in 34 s and published 1,611,679
bytes with sha256 `77a6f012…`, byte-identical to the GitHub Pages file. Vercel's
new-project default protected the production domain with its sign-in page, so
Deployment Protection was set to "Only Preview Deployments" with the owner's
approval; the public URL then answered 200, loaded nothing but itself, logged
nothing to the console, honoured the `#index=rtree&frame=400` deep link, and its
pause, index, dispatch and slider controls worked.

**Impact:** Configuration and documentation only. Nothing paid was created.
`vercel link` also connected the GitHub repository to the project, so merging
the pull request will deploy `main` to the same URL automatically.

### 2026-10-20 — Vercel deployment of the dashboard

**What:** Added `vercel.json`, `tools/vercel_build.sh` and `.vercelignore`,
ignored `public/` and `.vercel/`, and documented the deployment in
`docs/DEPLOYMENT.md` (new §2; the later sections are renumbered). The build
command compiles the engine on Vercel's Amazon Linux build image with
`make dashboard CXX=g++`, copies `dashboard.html` to `public/index.html`, and
repeats CI's evidence checks (no tracked file changed, benchmark table equal to
the committed CSV, nothing loaded from the network) before that file is
published as the site's only page.

**Why:** A second free host for the same dashboard, built from the repository
rather than from a file copied off a laptop. Rehearsed in a container built
from `amazonlinux:2023` plus Vercel's documented package list: GCC 11.5, 8 s,
output byte-identical to the file GitHub Pages serves from the same commit.

**Impact:** Deployment configuration and documentation only; no engine, test,
benchmark or CI change. GitHub Pages is unchanged and remains the fallback. The
live URL goes into `docs/DEPLOYMENT.md` once the first deployment is verified.

### 2026-10-11 — One-page link sheet for the teacher

**What:** Added `docs/presentation/09_TEACHER_LINKS.md`: the five verified links
(repository, live deck, live dashboard, slides PDF, benchmark results), the
offline backup and the command to run on the day.

**Why:** Requested as a single file to keep and send, separate from the fuller
link table in `05_LINKS_AND_RESOURCES.md`.

**Impact:** Documentation only.

### 2026-10-11 — Deploy fix verified on the live site

**What:** Recorded in the presentation kit (`00`, `05`) that the deploy-workflow
fix was deployed and checked, and corrected the last-minute checklist (`06`),
whose expected `git log -1` result predated pull request #4.

**Why:** Pull request #4 merged as `60d8bec`, and its main run 38153391670
passed every job: the six gates, `bench` (benchmark step succeeded, artifact
uploaded), `build` (guard: "site built from 60d8bec as committed") and `deploy`.
Pages deployment 6998053191 deployed `60d8bec` successfully. Checked afterwards
against that commit:
- the live `slides.html` is byte-identical to `docs/REVIEW_SLIDES.html` after
  the workflow's chart-path rewrite, and its slide 8 row is 239 µs, 33.7×
  (31.7–33.7×) and 224× (211–224×);
- the chart and the three screenshots are byte-identical to the committed files;
- the dashboard's embedded benchmark table equals the committed CSV row for row
  (`brute` 238.5808 at 100,000 zones);
- in a browser, the deck's images and chart load and the dashboard renders with
  no console errors.

**Impact:** Documentation only. The kit keeps the instruction to check slide 8
before sharing a live link, because every later push to `main` redeploys.

### 2026-10-11 — Pages deploy: main deploys never cancelled mid-run; benchmark numbers from committed results

**What:** Two changes to `.github/workflows/deploy.yml`, and the documents that
describe its behaviour. Concurrency is now one group per pull request, where a
newer push cancels the superseded run, and one group per branch for pushes and
manual runs, where a running run is never cancelled. GitHub still keeps only one
waiting run per group, so a waiting main run is replaced by a newer one and only
the newest waiting commit deploys. The benchmark moved out of the job that
builds the site into its own informational `bench` job. On success it uploads
its CSVs and `environment.txt` as an artifact. On failure or after a 15-minute
step timeout it raises a warning and uploads nothing (`continue-on-error`
replaces `|| true`). The site `build` job now runs only `make dashboard` and
copies committed files. It then fails if any tracked file differs from the
commit, if slides.html or the chart differ from the committed files, or if the
dashboard's benchmark table is not the committed CSV. DEPLOYMENT.md and the
presentation kit (`00`, `01`, `05`, `07`) were updated to match.

**Why:** Both problems occurred in real runs. On 2 October, two pull-request
runs entered the shared `pages` group three seconds after main run 36990828476
started, and cancelled it. That time no content was lost: `7e3a236` was a
history rewrite of the already-deployed `6656b74`, with the same tree. Any main
commit with new content would have stayed undeployed until the next main run.
On 24 August, three main runs were cancelled by newer main pushes. The build job
also ran `make bench` before it assembled the site. That rewrites the committed
CSVs, redraws the chart and re-renders the tables in README, RESULTS and the
review deck, so the live slide 8 and the dashboard showed the CI runner's
timings under "one laptop" captions. Rendering the committed tree from the
benchmark CSVs of run 38136419795 reproduces the live `slides.html` and chart
byte for byte.

**Impact:** No engine, test or data change. The six gates still guard `bench`,
`build` and `deploy`, and the deploy condition is unchanged. A newer main run now
waits for the previous run to finish, about seven minutes, instead of cancelling
it. Verified locally: actionlint 1.7.12 reports no workflow errors, and its
shellcheck notes are the same ten that `main` already has. The `build` job's
steps, run in a clean clone, produce a site whose slide 8 row and dashboard table
equal the committed CSV. They fail at the guard when the CSV is overwritten the
way `make bench` did. An independent three-lens review found ten corrections
before the first push; all are applied.

### 2026-10-11 — Presentation kit updated after pull request #3 merged

**What:** The kit's statements about the pull request and the live site were
brought up to date after the merge into `main` (merge commit `e794816`, run
38134207816 green including the Pages deploy): the state note, the branch to
check and the links to share in `00_START_HERE.md`; the live-site section, the
link table (GitHub file links now point at `main`) and what to send the teacher
in `05_LINKS_AND_RESOURCES.md`; the branch and commit checks in
`06_LAST_MINUTE_CHECKLIST.md`; the CI run cited in `02` and `07`; and the
"GitHub Pages is outdated" entry in `07_DEMO_FAILURE_PLAYBOOK.md`, replaced by
two entries for the situations that can now happen.

**Why:** The live site was checked, not assumed: `slides.html` now serves the
review deck and the dashboard is the current build. It also showed something
the kit did not say. The workflow's build job runs `make bench` on GitHub's CI
runner before it builds the site, so slide 8's table and chart and the
dashboard's experiment table on the live site are that runner's timings (at
this deploy: brute force 329 µs, quadtree 36.0×, R-tree 198× at 100,000 zones,
against the committed 239 µs, 33.7× and 224×), under captions that say one
laptop (slide 8 adds "Apple M4"). The kit now says so, directs slide 8 to the
local deck or the PDF, and gives a sentence to say when sharing a live link.
Two rounds of independent read-only review then found further problems, all
fixed: the live chart is CI data too; the CI job count; which caption says what;
which job runs the benchmark; how a deploy can be cancelled and restarted;
live-site lines that would have gone stale on the next push; leftover "until
committed" and "this commit" wording, including in the spoken script; differing
advice on sharing live links; and a wrong reason given for not rerunning
`make bench` before the review.

**Impact:** Documentation only. The deploy behaviour itself is unchanged and is
the remaining fix: the site should be built from the committed results.

### 2026-10-11 — Presentation kit for the guide review (`docs/presentation/`)

**What:** Nine documents and one PDF under `docs/presentation/`, written for
presenting the project live: a master checklist (`00_START_HERE.md`), a spoken
script in a 5-minute and a 10-minute version, a click-by-click runbook for the
nine `make review` steps with the exact expected output of each, the dashboard
controls and the slides, a presenter's explanation of the whole system at two
levels tied to the source files, a 46-question Q&A bank with short and deep
answers, sources and the qualification that prevents an overclaim, a link sheet
(every GitHub and Pages URL checked, stale live pages flagged), a 15-minute
checklist, a failure playbook with a fixed fallback order, and a rehearsal
self-assessment. `SafeTrail_review_slides.pdf` is the review deck printed by
headless Chrome from a temporary landscape copy (1440 × 900 px pages; 10 pages,
verified with pypdf), kept as the shareable offline backup; the HTML deck stays
the primary. Nothing outside the new folder changed except this entry. Verified
while writing: `make review` (33 s, all nine steps), `tools/review.sh 5` and
`8` on their own, `make help`, the dashboard controls, every relative link and
source citation in the kit (`tools/check_docs.py`, and `make validate` passed in
30 s with the kit in place), the live site's titles
(still the 17 September deploy of `main`), and the PR / CI state (#3 open,
run 38035618082 green on 76b63af).

**Why:** The review material in `docs/` says what the project is; the kit says
what to do with it in the room, including when something breaks, in enough
detail to follow when nervous.

**Impact:** No code, test, benchmark or existing document changed.

### 2026-10-09 — Project-review readiness: `make review`, review docs, dashboard polish

**What:** Prepared the repository to be demonstrated live. `make review`
(`tools/review.sh`) runs the whole story from real, seeded runs: the scenario,
brute force, the quadtree and R-tree on the same hour, a byte-for-byte comparison
of the three event streams, one tourist's enter/exit history, the hour with and
without the hysteresis filter, benchmark sections 5, 10 and 9 run live
(counts, which are deterministic), the committed section-1 results shown with
their environment and run-to-run ranges (the dress rehearsal replaced a live
timing run here: a number that moves with the machine's state and may
contradict the README is a distraction, not evidence), then `make test`,
`make determinism` and the dashboard; `PAUSE=1` steps through it, a step number
runs one step. New docs: `REVIEW_DEMO.md` (the 5-minute
script with what to show, say and answer), `REVIEW_QA.md` (the questions a
reviewer asks, answered from the code) and `REVIEW_SLIDES.html` (ten slides;
the benchmark table is generated by `tools/render_results.py`, which now also
targets that file, so it cannot go stale against the CSVs). The README's first
screen was rewritten for a reader who has never seen the project — what, why,
what was built, why it is interesting, the result, how to run it — and links the
review material. The dashboard's side panel grew to 390 px with 12 px text, and
its internal "[GAP n]" cross-references were removed from the dashboard and the
headless output; the course-concepts note now points at the file's real path.
The README screenshots were regenerated from the new dashboard. CI publishes the
review deck as the site's slides page.

**Why:** The bottleneck was no longer depth but demonstrability: one command,
nothing to remember, and every number on screen produced in front of the viewer.

**Impact:** No engine behaviour changed. From a clean build on this Mac: 45 test
files pass with `-Werror` (Apple clang 17); `make check`, `make determinism`,
`make ubsan`, `make validate` (including Make/CMake byte agreement) and
`make analyze` (0 findings) pass; `make review` runs in about 50 s once built
and twice printed identical output. CI on pull request #3 passed every job on
2026-10-02 — including g++ 13 with `-Werror`, ASan + UBSan, the mutation check
and macOS — so the GCC and ASan gates that earlier entries recorded as unrun
have now run.

### 2026-10-01 — Release validation: every claim against its evidence

**What:** A last pass before release, adding no features. The reconciliation
step was reviewed against the ten questions it invites, then measured: the new
`make bench` §18 times the whole `evaluate()` per fix on trajectories with GPS
jumps. At constant density the cost barely moves while zones grow from 5,000 to
50,000, and step 9 touches about a third of a zone per fix. The interval tree's
bound was corrected to O(min(n, (k + 1) log n)) for k results, five documents
and the header; O(log n + k) is a centred interval tree's. The benchmark's
result checksum, a plain sum of ids, could not tell {1, 4} from {2, 3}; it now
mixes each id first. Make and CMake builds are now required to agree byte for
byte. The current regression tests were rebuilt against the pre-audit commit:
five fail there as documented, four no longer compile, and TESTING.md now says
which. That check also showed the hysteresis golden test still passed on the
pre-audit code, because it compared filter-off with filter-on. It now gates on
the noise-free target, as `make bench` §10 does, and fails 2 of 11 on the old
code. The benchmarks were regenerated on a clean commit. Hand-typed figures that
went stale (quadtree "23–28×", interval tree "14–44×") now describe the shape
and leave the numbers to the generated tables. The README and RESULTS now say
the headline range is one session's: the R-tree measured 223–235× today and
102–114× on 28 September. The persistent index's byte cost per change, the
untested cross-OS determinism claim, and five interview questions the guide did
not answer (hysteresis, the failed speedup claim, real GPS telemetry, what
mutation testing does not prove, what reconciliation costs) were written up.

**Why:** The standard for release is that every statement survives "show me the
code, the test, the benchmark". Several did not quite.

**Impact:** No engine behaviour changed. From a clean build: 45 test files,
11,844 checks, 0 failures with `-Werror` (Apple clang 17); stress, determinism,
header check, static analysis (0 findings), UBSan, CMake + ctest, demo,
dashboard and `make validate` pass; mutation 22/22. ASan cannot run on this Mac:
the first binary spun inside ASan's own initialisation, before `main`, and was
stopped; Linux CI remains authoritative for it. GCC `-Werror` has still not run:
there is no GCC here, and CI builds this branch only when it is pushed or opened
as a PR.

### 2026-09-29 — Re-validated every commit from clean clones; fixed a flaky mutation check

**What:** Checked each commit on the branch on its own (docs references,
rendered-results check, `make test` with `-Werror`, determinism) and ran every
Makefile target on a fresh clone of the final commit. One mutation-check run
reported a survivor that earlier runs had killed. The tests were fine; the
script was not: macOS's make compares timestamps to the second, so a mutant
written in the same second as the previous build was never compiled. The script
now waits for the next second before every write. The docs pass corrected
`DATA_PROVENANCE.md`, whose seven `file:line` citations and byte counts had
drifted. It also qualified the résumé bullets as benchmark and simulation
results ("synthetic 100k-zone benchmark", "simulated GPS drift"), added
"mutation score as proof" to the do-not-claim list, and corrected "ratios moved
by up to 2×" to more than 2×. RESULTS.md now also reports that two uncommitted
clean-clone runs measured the R-tree at 206× and 236×.

**Why:** A 22/22 that depends on sub-second timing is not a measurement, and a
résumé line should not read as a guarantee.

**Impact:** No engine code changed. With the fixed script the mutation check is
22/22 in three consecutive full runs. Every commit passes its own gates; the
clean clone passes test, check, determinism, UBSan, CMake + ctest, stress,
static analysis, validate, bench (all checksums equal), dashboard and the docs
checks. GCC `-Werror` still has not run: CI builds this branch only once it is
pushed or opened as a PR.

### 2026-09-28 — Integrated with origin/main and re-validated on the result

**What:** Committed the audit as four commits (core fixes and tests; benchmark;
build hardening; docs and CI) and rebased them onto `origin/main`, which had
three docs-only commits. Conflicts were resolved file by file: this branch's
README, INTERVIEW, RESUME, screenshots and `.gitattributes`; `origin/main`'s
reframed defect-log intro and "Pass" naming (the audit became Pass 6), its
WORKLOG wording fixes, and its "technologies used" résumé section. Each replayed
commit was built and tested on its own. Integration also found and fixed three
small issues: `make bench` flagged every run as "uncommitted" in
`environment.txt`; CI's runner images floated, so the GCC version was not
pinned (now `ubuntu-24.04`, g++ 13); and the interval tree's header claimed a
use it does not have. Benchmarks were regenerated on the clean integrated
commit, and the interview guide gained answers to the hardest questions the
implementation invites.

**Why:** The previous pass lived only in an uncommitted working tree on a stale
base; it had to become reviewable history on top of the current `origin/main`
without losing either side.

**Impact:** No engine behaviour changed. The full suite, stress, mutation
(22/22), UBSan, static analysis, clang `-Werror`, CMake + ctest and determinism
pass on the integrated history. GCC `-Werror` has not run yet: there is no GCC on
the development machine, and CI builds this branch only once it is pushed.

### 2026-09-28 — Hostile audit: ten defects, a new test and benchmark regime, docs rebuilt

**What:** A full audit of the core with one question per structure — what input
makes it disagree with its oracle? Answered with new randomised differential
tests (every spatial index over seven hostile workload profiles; the persistent
quadtree against a replay oracle; the whole engine under all four indexes),
invariant audits after every operation (`check_invariants()` added to the
quadtree, R-tree and persistent index), and a mutation check that injects 22
known bugs and requires a test to fail for each. Ten findings were fixed, each
with a regression test that fails on the old code: the evaluator never observed a
zone again once it left the candidate window (missed exits, silent re-entries);
the hysteresis filter let Uncertain verdicts through (about 60% of the demo's
enter/exit events were flaps); the index query box was 0.11% too narrow;
the on-boundary tolerance was 11 cm thick on a 1 m edge; the sweep line called
degenerate self-intersecting rings simple; interval-tree deletion broke its own
ordering invariant on duplicates; the persistent quadtree's removal copied every
node it visited, and it trusted commit times to be ordered; the zone loader did
undefined double-to-integer conversions on hostile files. The benchmark was
rebuilt (calibrated interleaved samples, paired ratios, checksums, recorded
environment, run-to-run ranges, a fixed-density sweep, an end-to-end
filter+refine benchmark, build/memory/update costs, the interval tree against a
linear scan, and a hysteresis experiment measured against noise-free truth).
Docs now render every benchmark table from the CSVs. Build: one warning list for
Make and CMake, `-Werror` in CI on gcc and clang, static analysis, `make
validate` / `stress` / `mutation`. Course material moved to `docs/course/`;
seven empty placeholder headers and a stub server app deleted.

**Why:** Presenting the project as a flagship means every claim has to survive a
skeptical reader. Several did not: the README's headline speedup did not
reproduce, and the demo's event stream was dominated by an artefact.

**Impact:** 45 test files (~11,800 checks), 22/22 mutants killed, UBSan-clean.
Headline numbers changed and are now quoted as ranges with their workload. Full
record: [DEFECT_LOG.md](DEFECT_LOG.md) pass 6, [TESTING.md](TESTING.md),
[RESULTS.md](RESULTS.md).

### 2026-09-12 — Professor-level final review pass

**What:** A strict end-to-end review before merge. (1) Audited every primary doc for
numeric/terminology contradictions and reconciled the stragglers to
[RESULTS.md](RESULTS.md): the "brought it down to 33×" and "32.7×" narrative
numbers → ~35×; a stray "6.5×" STR figure → ~6×; DATA_STRUCTURES hysteresis
white-noise 93.9% → 94.0% (the measured value); the 14.1×→32.7× root-fit anecdote
re-framed as historical so it no longer reads as a competing current headline.
(2) Added a **main-experiment panel** to the dashboard — the brute-force vs
quadtree vs R-tree table (dataset size, latency, speedup, candidates) sourced from
`bench/results/index_scaling.csv` (the same file RESULTS.md uses), plus a live
equivalence pass over the run's own zones reporting real query count and mismatch
count (3,000 queries, 0 mismatches). (3) Added a "why the index works" panel and a
"course concepts demonstrated" panel (five core structures → concepts), and
reframed the persistent-index panel around "same query, different historical
version" (Wards Lake in force: no at 00:20, yes at 00:30). (4) Added
[PROFESSOR_REVIEW.md](course/PROFESSOR_REVIEW.md) and a five-core→concepts table to
COURSE_MAPPING.md.

**Why:** Final defensibility pass — one source of truth for every number, the main
experiment visible in the demo itself, and the examiner's likely questions answered
in writing.

**Impact:** Docs + additive read-only dashboard export only; no engine behaviour
changed. All gates pass; dashboard verified in a browser with no console errors.

### 2026-09-12 — Dashboard: index-mode switch + persistent-index visualization

**What:** Added two visualizations to the generated dashboard, both driven by real
engine data (no mock-ups):

- An **index-mode switch** on the existing overlay button that cycles
  **off → brute force → quadtree → R-tree**. Brute force draws every zone's box with
  an "all N zones tested (O(n))" caption; quadtree draws its disjoint grid; R-tree
  draws its overlapping envelopes. To feed the R-tree mode, added
  `RTree::collect_node_boxes()` (mirroring the quadtree's) and built an R-tree over
  the same zone set in the exporter.
- A **persistent-index panel** showing a window of consecutive versions as mini
  node-cell maps. Cells shared with the previous version (by pointer identity) are
  dimmed; the freshly-copied root-to-leaf path is highlighted, with a "+N new / M
  shared" caption. Added `VersionedIndex::viz_versions()`, a read-only walk that
  flags each node shared vs new. In the `make dashboard` run this shows +14 new /
  115 shared per mutation — path copying made literally visible.

**Why:** The professor-facing ask was to *see* the data structures at work. The
comparison and the persistence were previously only in `make bench` numbers.

**Impact:** Additive only — new read-only methods and export fields; the evaluation
core and all existing behaviour are unchanged. `make test`, `make check`,
`make ubsan`, `make determinism`, and `make dashboard` all pass; the dashboard was
verified in a browser with no console errors.

### 2026-09-12 — Redesign around five core data structures for the course viva

**What:** Reorganised the project's *narrative* (not its code) so the data
structures are unmistakably the deliverable. Concretely:

- Declared **five core structures** — brute force, quadtree, R-tree, interval tree,
  persistent quadtree — and gave them top billing everywhere. Everything else is now
  labelled a **Level-4 extension**.
- **Rewrote `README.md`** to lead with the problem, the five structures, a
  data-structures table, the one-query hot path, and the brute-force-vs-quadtree-vs-
  R-tree experiment. Added a "60-second explanation" and "five questions this project
  answers". The eleven-gaps research narrative moved to an Extensions section at the
  bottom.
- **Added `docs/RESULTS.md`** as the *single source of truth* for every measured
  number. All other docs now defer to it. Numbers were re-measured with a fresh
  `make bench`; no figure was invented or hand-edited away from measurement.
- **Added `docs/VIVA.md`** (the 20 examiner questions, answered from the code),
  **`docs/COURSE_MAPPING.md`** (each module → syllabus concept, CORE vs EXTENSION),
  and **`docs/DEMO_SCRIPT.md`** (a literal 5-minute demo script).
- **Simplified `docs/PRESENTATION.md`** to 10 core slides + an appendix, and
  reorganised `docs/DATA_STRUCTURES.md` (five-core section first) and
  `docs/ARCHITECTURE.md` (canonical linear pipeline up top).
- **Added a real 10,000-zone row** to the scaling benchmark
  (`apps/safetrail_bench.cpp`) so the README's size ladder (1k/10k/100k) is fully
  measured rather than interpolated, and a dependency-free **chart generator**
  (`tools/plot_scaling.py` → `bench/plots/index_scaling.svg`).
- **Audited claims for consistency:** reconciled the headline speedups (~35×
  quadtree, ~240–260× R-tree band) and clarified the test-count claim (≈770
  assertion *sites*; 11,616 checks *executed* at runtime).

**Why:** The implementation was strong but had become too broad to explain or defend
— the story led with tourism-application features and an eleven-gap research
narrative, burying the actual graded work. The goal was coherence and defensibility,
not more features.

**Impact:** No core implementation changed except the one-line addition of a 10k
benchmark row. `make test`, `make bench`, `make determinism`, `make check`,
`make dashboard`, and `make cmake-build` all still pass. A reader can now answer
"what is this project?" in one sentence and defend the five structures from the docs.

### 2026-09-05 — Make the determinism claim true for the program, not one build of it

**What:** Added `-ffp-contract=off` to both build systems, and corrected the two
places that described determinism more strongly than the code delivered.

**Why:** Checking whether the project was ready to publish, the dashboard CI had
deployed did not match the one built locally — 81,202 events against 80,917. Not a
formatting difference: a different number of events. Narrowing it down:

```
macOS / clang -O0   80,916 events   root 0e5ada65...
macOS / clang -O2   80,917 events   root acf2610b...
Linux / g++   -O2   81,202 events   root 59736c1b...
```

Three builds of one program, three answers, each internally consistent and each
reproducible on its own. So it was not uninitialised memory or a race — the suite
is clean under UBSan and under ASan in CI — it was floating-point contraction. Both
compilers may fuse `a*b + c` into a single FMA, which keeps more intermediate
precision than the two separate operations; whether they do depends on the
optimisation level and the compiler. The simulation is a long chain of
floating-point arithmetic feeding threshold comparisons, so one last-bit difference
in a distance flips an inside/outside test, which changes an event, which changes
every event after it.

`-ffp-contract=off` costs a handful of unemitted FMA instructions — unmeasurable
here, since the hot loop is index traversal and branchy geometry rather than
arithmetic throughput — and buys exact agreement:

```
macOS / clang -O0   81,202 events   root 59736c1b...
macOS / clang -O2   81,202 events   root 59736c1b...
Linux / g++   -O2   81,202 events   root 59736c1b...   (what CI publishes)
```

**The claim that was wrong.** `sim/mobility.hpp` said the xorshift PRNG "makes runs
reproducible across platforms and standard-library versions -- which matters
because the golden replay tests compare byte-identical output." The first half is
true: the random *stream* is integer arithmetic and is identical everywhere. The
justification clause was not — the stream feeds Box-Muller and then haversine
distances, and identical random integers can still produce different runs if the
arithmetic differs. `make determinism` and the golden tests compare two runs of the
*same binary*, so they were valid tests; they simply did not test what the comment
implied. Both now say what holds.

**How far it goes, measured after deploying.** The published dashboard against a
local build: 1,553,101 bytes, **173 differing, all in the dispatch section** (the
greedy/optimal totals and the responder -> incident lines). The evaluation core is
byte-identical -- same events, same Merkle root, same alerts, flaps, anomalies,
incidents, index statistics. Dispatch survives because it argmins over accumulated
haversine path costs, and haversine calls `asin`/`sin`/`cos`, whose last-ulp
results differ between Apple's libm and glibc. Contraction was the fixable half;
this half would mean shipping our own transcendental functions, which is not a
trade worth making for a course project. Documented in README rather than papered
over, and explicit tie-breaks do not help -- the values genuinely differ, so the
tie-break never fires.

**Impact:** the evaluation half of the dashboard published at the live URL is now
byte-identical to one built from a clean checkout on a different OS and compiler,
which is the property the replay harness was always claimed to have. Suite green,
769 assertions, 0 failures.

### 2026-09-05 — Closing the last gaps between claim and code (tier 5)

**What:** Tier 4 audited behaviour against claims and fixed twelve defects. This
pass re-audited the tree that tier 4 left behind, looking specifically for the
things a big correctness pass tends to leave: complexity claims that are true for
typical data but not for *our* data, a module built but never wired to a caller, a
brute-force oracle that is not actually an oracle, and documentation that describes
the project as it was two tiers ago.

Five code defects, two of them real bugs rather than imprecision:

1. **The interval tree's delete was O(n) on exactly the data this project has.**
   The BST key was the interval's low endpoint alone, so intervals sharing a start
   time — every zone whose closure begins at midnight — formed a block of equal
   keys with no internal order. Rotations scatter such a block to both sides of a
   node, so `remove()` could not descend a single path: on a key match with the
   wrong payload it searched the right subtree and then the left, degenerating to a
   full traversal. The header and the complexity table both said O(log n). Now the
   nodes carry a total order `(low, high, value, seq)` — `seq` being a per-insert
   counter, so no two live nodes ever tie — and removal compares on the
   `(low, high, value)` triple, which is monotone in that order, so the nodes
   matching a triple form one contiguous in-order run and an ordinary descent lands
   in it. One path, always. The structural audit was strengthened to check the
   composite order rather than `low` alone, which is what would have caught the
   original problem.

2. **The k-d tree and its "oracle" were minimising different distances.**
   `RoadGraph::nearest_node_linear()` — kept as the brute-force reference, in the
   same spirit as `BruteForceIndex` — scanned with haversine, while the k-d tree
   minimises its own local tangent-plane metric. Those rank two candidates
   differently when the candidates are within the plane's error of each other, so
   the "oracle" was not an oracle: a disagreement could mean either a search bug or
   nothing at all. The existing test ran one 40×40 grid and passed; a new benchmark
   at 64×64 reported *same node: NO*. Both now use the tree's metric, so they agree
   node-for-node and a disagreement means a real bug. The modelling difference is
   measured separately rather than assumed away: on a 4,096-junction grid the plane
   and the great circle pick different junctions on **1 probe in 4,000**, and the
   plane's choice is **2 mm** further — four orders of magnitude inside GPS noise.
   That test pins the exact configuration that exhibits it, and asserts the case
   actually occurs, so the bound cannot become vacuous.

3. **The sweep line was built, tested, and called by nothing.** `polygon.hpp`
   claimed self-intersection detection was "Bentley-Ottmann sweep line,
   O((n+k) log n)"; `validate()` ran the O(V²) pairwise scan, and `sweep_line.cpp`
   — a genuine Shamos–Hoey sweep over a hand-written AVL status structure — had no
   production caller at all. Three things were wrong at once: the algorithm name,
   the complexity, and which code ran. `validate()` now dispatches to the sweep at
   `kSweepThresholdVertices`, outer ring and holes alike; the pairwise version stays
   as the oracle and as the faster path below the threshold. The threshold is read
   off a measurement (§12 of `make bench`: 0.89× at 48 vertices, 1.04–1.11× at 64) rather
   than guessed, and both branches are asserted to give identical verdicts on rings
   either side of it. It is Shamos–Hoey, not Bentley–Ottmann — existence, not
   enumeration — and that name is now right in all six places it appeared.

4. **The timing wheel claimed unconditional O(1) and could not cancel.**
   `advance()` steps tick by tick, because that is what makes the rounds comparison
   correct, so a jump of D ticks walks D slots. Amortised over the timers it is
   O(1) each; per call it is not, and "O(1) amortised" in a complexity table hid the
   one thing worth knowing about the structure. The claim is now
   `advance O(Δticks + fired + held)`, with the reason spelled out. Cancellation was
   lazy — leave the entry, ignore it when it fires — which made `pending()` count
   timers nobody was waiting on and let the wheel's memory track *total* alerts
   raised rather than live ones, the same unbounded-growth-under-churn failure the
   hash table's tombstone policy exists to prevent, one module over. `cancel()` now
   removes the entry, and `EscalationTracker::acknowledge()` uses it.

5. **Polygon hole validation had no stated policy for boundary contact.** A hole
   flush against the outer ring, or touching another hole at a single vertex, was
   rejected by the implementation but by nothing that said so. Contact pinches the
   region to zero width, and "is the pinch point inside?" has no answer the two
   containment implementations could agree on — so refusal is right, and it is now
   documented in `polygon.hpp` and `GEOMETRY_EDGE_CASES.md` alongside the
   *opposite* convention for containment (a point on a boundary is inside), with
   the reason the two rules differ. Both are now tested, including the near-miss
   that must still be accepted.

**Documentation.** The code is the source of truth, so every claim that had
drifted was corrected against it, not the other way round: `DESIGN_DEFENSE.md`
still described the binary heap as an unbuilt stub and "~15 modules" as designed
rather than implemented; `DEPLOYMENT.md` said `sync/` was a stub and that 28 test
files gated the deploy; `slides.html` reported 233 checks across 12 files and "23
modules built, ~13 stubbed"; `PRESENTATION.md` called the sanitizers advisory when
they gate. Benchmark figures were regenerated and re-quoted from this run, with the
R-tree's headline given as a 230–250× band because that is how much it actually
moves between runs.

**Caught by CI, after the push.** Turning the sanitizer gate on for `main` for the
first time immediately paid for itself: `sha256(nullptr, 0)` — reached by
`MerkleLog::root()` on an empty log, because RFC 6962 *defines* MTH({}) as
SHA256() — did `data + 0` and `memcpy(dst, nullptr, 0)`. Both are undefined on a
null pointer even at length zero, and both work on every machine anyone had run
them on. Fixed at the source, with the empty-input digest now pinned to its NIST
value rather than merely not crashing.

The honest follow-on: **`make ubsan` locally is weaker than the CI job, not just
narrower.** Apple clang's `-fsanitize=undefined` does not flag that memcpy at all;
g++'s does. Verified with a four-line reproducer rather than inferred, and now
said out loud in the Makefile — a green local sanitizer run is not a promise that
CI will be green.

**Impact:** 691 → **769 assertions across 39 files**, 0 failures. Whole suite clean
under UBSan; ASan remains CI-only because an empty `int main(){}` linked with it
still hangs on macOS 26 / Apple clang 17 (verified again this pass, not assumed).
`make check`, `make test`, `make ubsan`, `make determinism`, `make bench` and
`make dashboard` all pass. Three new benchmark sections — self-intersection
crossover, interval-tree churn, node snapping — and the deterministic-replay test
now compares the exported dashboard HTML and the serialised index blob **byte for
byte**, with SHA-256 digests, rather than only the event stream. CI gained a
Make/CMake source-set equality check and now gates the deploy on the macOS build
as well.

### 2026-09-04 — Correctness and invariant hardening (tier 4)

**What:** A deeper audit than tiers 1–3, which had checked what the project
*claimed*. This one checked what it *did*: every structure's behaviour under
deletion and churn, every serialisation format against malformed input, every
place two layers could disagree about the same question, and every asymptotic
claim against the code implementing it. Twelve defects fixed; the full
before/problem/fix/test ledger is [Tier 4 in
DEFECT_LOG.md](DEFECT_LOG.md).

The ones that mattered most:

1. **The persistent index answered historical queries with today's rules.** Zone
   validity lived in a mutable current-state array, so `query_at(t)` fetched the
   right historical geometry and then filtered it with whatever the rules had
   since become. The one question the structure exists to answer returned an
   answer that had never been true at any point in time. Validity is now a
   per-zone append-only log of `(version, Validity)` records — O(1) per change,
   O(log h) lookup — so the structural-sharing argument survives intact rather
   than being traded for a per-version snapshot.

2. **Serialisation lost information that changed answers.** The road-graph format
   wrote one line per unordered pair and reloaded through `add_road()`, so one-way
   streets came back two-way and non-geometric weights came back as distances —
   shortest paths through a round-tripped graph *differed*. Format v2 writes
   directed edges with their own weights (v1 still reads). The GeoJSON writer
   silently dropped kind, dwell, validity, jurisdiction, margins and every hole,
   and concatenated names unescaped so a zone named `Nohkalikai "Falls"` produced
   a file its own loader rejected. Both are now byte-identical round trips with
   field-by-field tests.

3. **The candidate cap could lose a breach.** Overflow was handled by
   `resize(cap)` — truncation in quadtree traversal order, which has nothing to do
   with risk. In a safety system a dropped candidate is a false negative. The
   default policy now treats the cap as a diagnostic and evaluates everything; the
   capped mode is opt-in, ranks by (distance, severity) before cutting, and
   reports what it dropped.

4. **Structures decayed under churn.** Quadtree deletion never collapsed a
   subdivision, R-tree deletion never condensed, geohash query padding only ever
   grew, and the hash table doubled to make room for tombstones — so a table
   churning a fixed 100-key live set grew without bound. All four fixed and
   measured: quadtree 309 → 33 nodes after deleting 900 of 1,000 and 1.00× across
   four full cycles; geohash keys scanned per query 489 → 110; hash table zero
   growths across 50,000 churned keys.

5. **Interval tree deletion was O(n) tombstoning** in the structure whose selling
   point is O(log n) — and it broke the AVL evidence, because `count_` fell while
   the height did not, so `balanced()` compared a real height to a fictional *n*.
   Replaced with real AVL deletion plus a `check_invariants()` structural audit.

6. **The two containment implementations disagreed about holes.** Kept
   specifically to cross-validate each other, they returned opposite answers for
   the interior of a counter-clockwise hole inside a counter-clockwise shell —
   which is what most GeoJSON producers emit. Found by the new hole test, which is
   exactly the job the second implementation is there for.

7. **Determinism was a claim with nothing checking it.** Explicit tie-breaks added
   to both shortest-path frontiers, the k-d tree build and queries, equal-cost
   parent selection and the Hungarian scan; `make determinism` and
   `golden/determinism_test` now gate it.

Also: `geo/segment.hpp` (one definition of the segment predicates, previously
written three times with three epsilons), `geo/projection.hpp` (planar arithmetic
in metres instead of degrees, with a measured error budget), `util/bytes.hpp`
(explicitly little-endian codec — three formats claimed a fixed layout while doing
host-endian `memcpy`), a hardened JSON parser, jurisdiction containment that works
on concave regions, and R-tree **STR bulk loading**.

**Why:** Tiers 1–3 made the project's *claims* honest. They did not check its
*invariants*, and an examiner who stops reading the docs and starts reading the
code finds invariants. Several of these — the persistent index filtering history
with current rules, the lossy graph round-trip, the truncating candidate cap —
would have been fatal in a viva precisely because the code looked correct and the
tests passed.

**Impact:** 691 assertions across 39 files (was 285/28), 0 failures. Whole suite
clean under UndefinedBehaviorSanitizer with `-fno-sanitize-recover`; ASan+UBSan
now gates CI over the whole suite rather than 2 of 28 files. `make test` went from
~4 min to ~23 s by compiling the core once into an archive instead of per test.
Make and CMake now glob the same source set, so they cannot drift.

**One new result, not a fix:** switching the R-tree's `build()` from repeated
insertion to STR bulk packing made queries **6.5× faster** on the same data with
the same query code, and the tree 33% smaller — taking it from ~33× over brute
force at 100k zones to ~247×. Same machine, same benchmark: the difference is
entirely how the tree was assembled.

**Honest note:** AddressSanitizer cannot run on this development machine at all —
macOS 26 with Apple clang 17 hangs any ASan binary, including an empty
`int main(){}`, in dyld before `main`. ASan is authoritative in CI (Linux/g++) and
`make ubsan` exists so the local machine has a sanitizer it can actually run. That
is a platform limitation being disclosed, not sanitizer coverage being quietly
dropped.

### 2026-08-30 — Dashboard: operator console + structure visibility (remaining work, batch B/C)

**What:** Turned the dashboard from debug output into something that reads like an operator console and, crucially, makes the graded data structures visible on screen.

1. **Incident feed [GAP 5].** New top panel showing the largest correlated incidents as cards — "33 people · 1 card · Sonapani Waterfall Cliff · 75,763 alerts correlated into this incident." The correlation headline is now the first thing you see, not a buried counter. Exports the top incidents (people, severity, alert count, nearest authored hazard) from the correlator.

2. **Merkle proof, verified in the browser [GAP 9].** New evidence panel commits the event stream to a Merkle root and exports one inclusion proof; a "verify offline" button recomputes the root from the leaf + proof using a hand-written **SHA-256 + RFC 6962** in JS. The recomputed root is compared to the exported root, so the ✓ is genuine — confirmed byte-exact against the C++ root (`6510c12b…`). The property Ethereum was used for, checked with no network and no chain.

3. **The spatial prune, made visible.** Selecting a tourist now draws the query neighbourhood (white dashed) and highlights the index cells it actually touches ("N index cells touched") — the O(log n + k) story on the map, not just in a counter.

4. **Panels cleaned up.** Rules-in-force is grouped and colour-coded, collapsing repetitive families (`Deep Water ×18`, `Dense Forest ×14`) and sorting in-force restricted/caution first. The change log collapses the 00:00 bulk load into one line and shows the real mid-run validity windows (Wards Lake 00:30–01:30, Love Jungle from 00:45) — the GAP 3 "rewind" made legible. The event stream drops synthetic-zone events (scale-test geometry, not hazards). Added a "saved by Hungarian" counter so the greedy-vs-optimal gap is explicit.

5. **Export correctness.** The exporter now uses the real `Zone.synthetic` flag instead of sniffing the zone name.

**Why:** The engine work made the results real, but the deliverable still hid them — the 33-person incident, the working index prune, the offline-verifiable evidence were all invisible. A resume/portfolio artefact is judged on what a viewer can see and try.

**Impact:** Dashboard regenerated and verified in-browser: incident feed populated, Merkle proof verifies (JS root == C++ root), prune highlight renders, panels grouped, event rail free of synthetic noise. Suite green. Honesty held: the dispatch gap (615 m on this config) and the GAP-3 timeline show the real numbers — no dialling to flatter.

### 2026-08-30 — Consistency + housekeeping (remaining work, batch A)

**What:** Cleared the doc/deck staleness the hardening pass left behind, plus small housekeeping.

1. **TEAM_BRIEF §6 rewritten.** It still said *"23 modules implemented, 28 still stubs"* and listed ~11 built modules as pick-up tasks. Replaced with an honest "everything in the inventory is built and oracle-tested; the only stubs left are the serverless `server/` scaffolding" and a complete "What's built" table.
2. **Stale gap statuses fixed.** GAP 6 (offline sync), 10 (sweep-line validation) and 11 (jurisdiction) were marked ⬜/⚠️ in TEAM_BRIEF and "not yet built" in PRESENTATION — all three are built. Marked ✅; PRESENTATION's gap table now lists all eleven; its "Honest engineering" slide drops the "23 modules / 13 stubbed" line and adds the scenario/simulated caveats.
3. **Deck refreshed.** `safetrail-overview.pptx` said *"27 files, ~10,900 assertions"* (now 285/28) and listed *"get CI green — one test doesn't compile"* as a Next item (done). Patched in place; the Next item now points at the console-polish work.
4. **Removed a dead stub.** `src/sim/scenario.cpp` / `sim/scenario.hpp` were an empty `// TODO(impl)` — the scenario system lives in the simulator (`SimConfig::Scenario` + `apply_scenario`). Deleted; nothing referenced them and they weren't in the build.
5. **CI:** bumped `actions/checkout@v4 → @v5` to clear the Node-20 deprecation warning.

**Why:** The tiers made the numbers and claims honest, but left three docs and the deck asserting the old story — the same credibility gap, half-closed. A reviewer opening TEAM_BRIEF or the deck would see TODOs and counts that contradict the code.

**Impact:** Suite green (exit 0) after removing the stub. No functional code changed.

### 2026-08-25 — Positioning pass (tier 3): honest framing for a resume

**What:** Fixed how the project *presents itself*, so its breadth reads as depth and its claims survive an interview.

1. **"What this is — and isn't" callout** at the top of the README: a data-structures course project, not a shipped product; real geography, simulated people, on purpose; the simulator/dashboard/CI are scaffolding, not the deliverable; no mobile app, no live server. Points evaluators at the graded core (`geo/ index/ ds/ graph/`).

2. **Softened product overclaims.** "Runs fully offline on a device" → "runs the whole evaluation locally, no server, in simulation (there is no device or app)."

3. **Reframed the "no `std::`" rule** as a deliberate learning constraint for the course, explicitly *not* a production recommendation — heading off the "reinventing `std::unordered_map` is poor judgment" read.

4. **Added a "Resume framing" section** to `docs/DEFECT_LOG.md`: lead with one deep structure (the persistent quadtree) plus the ceiling analysis, a defensible one-line bullet, and a "don't" list (no vanity counts, no implied product, no unqualified O(log n)).

5. **Rewrote the GitHub About/description** to lead with the data-structures learning framing instead of "geofencing engine for tourist safety."

**Why:** On a resume, breadth reads as shallow and a "geofencing engine" implies a product that doesn't exist. An interviewer drills one thing; the honest, depth-first framing is what turns the project from a liability into a differentiator.

**Impact:** No code changed — positioning only. `README.md`, `docs/DEFECT_LOG.md`, and the GitHub repo description updated. Closes the resume-hardening pass (tiers 1–3).

### 2026-08-25 — Substance pass (tier 2): benchmark rigor + honest caveats

**What:** Made the headline numbers defensible under interrogation.

1. **Benchmark rigor.** `time_queries` in `safetrail_bench.cpp` did a single timed pass with no warmup. It now runs a **warmup pass, then 7 timed passes, and reports the median** plus the **best run and the run-to-run spread** (printed, and added to `index_scaling.csv` as `*_min_us` / `*_spread_pct` columns). At 100k zones the spread is ±3–10%, so "~33×" is now a figure with an error bar. Small-n rows (10–1,000) are flagged: their times are sub-microsecond and the spread is ±30–230%, so those speedups are noise, not results.

2. **Scenario-dependence stated.** The alert-correlation and dispatch figures depend on a scripted cohort converging on one hazard. Every results table now says so and reports **both** numbers — ~450:1 on a clustered incident, **~9:1 on a scattered run** — and points at `golden/incident_formation_test` as the guard.

3. **Baseline and data honesty.** Docs now state plainly that the speedup is a ratio to **our own brute force**, not an external library (there is no third-party baseline, by design), and that every figure is measured on **simulated** tourists under our own GPS-noise model.

4. **Worst case.** Verified the resume-facing summaries already qualify the spatial index as **O(log n + k) average** and disclose the O(n) worst case (DATA_STRUCTURES worst-case table, PRESENTATION §10). No unqualified "O(log n)" remained.

**Why:** "33× faster" with no error bars, no external baseline, and results you can dial by moving tourists around is a claim that collapses under a single sharp question. Reporting the method, the spread, the baseline, and the scenario-dependence turns each number into something that survives scrutiny.

**Impact:** `make bench` green, correctness gates pass. Headline holds under the stricter method — 100k: quadtree ~32×, R-tree ~35×, spread ±3–10%. Regenerated the committed CSVs. Files touched: `apps/safetrail_bench.cpp`, `README.md`, `TEAM_BRIEF.md`, `docs/DATA_STRUCTURES.md`, `docs/PRESENTATION.md`, `bench/results/*.csv`.

### 2026-08-25 — Credibility pass (tier 1): honest claims, real integration test

**What:** Closed the four claim-vs-reality gaps a reviewer would catch first.

1. **Fixed a false claim.** `TEAM_BRIEF.md` called the hash table "Robin Hood probing"; the code is (and always was) **linear probing with tombstone deletes**. Corrected to match the implementation. No Robin Hood references remain anywhere.

2. **Retired the vanity metric.** "10,941 checks across 27 files" counted `t::ok` executions *inside fuzz loops*; the actual figure is **285 assertion sites across 28 files**, dominated by two randomized tests. Every current-state doc (README, TEAM_BRIEF, DATA_STRUCTURES, PRESENTATION, DEPLOYMENT, the CI comment) now says "285 assertions across 28 files, each fast structure vs a brute-force oracle." Stale inconsistent counts (222/11, 233/12, 117) reconciled. WORKLOG history entries left as-is — they're a dated record.

3. **Added the integration test the suite was missing.** The correlator's unit tests passed on a single hand-fed batch while the running product compressed ~1.19:1, because nothing tested multi-tick accumulation. Added (a) three **cross-tick** cases to `alert/correlator_test` — alerts arriving one-per-tick fold into one growing incident; a gap beyond the window opens a fresh one; distance still separates — and (b) a new **`golden/incident_formation_test`** that drives the whole simulator and asserts the marquee behaviour end to end: the scripted cohort collapses into one incident of ≥15 people with ≥20:1 compression, and a scenario-off run forms no such mass incident. Both would have failed against the old batch-only correlator.

4. **CI portability.** `tests/ds/priority_queue_test.cpp` was missing `<string>`/`<cstdint>` (fine under Apple clang's transitive includes, broken under GNU libstdc++ on the runner) — the break that had been failing every Pages deploy. Fixed; swept the other 27 tests and confirmed they pull those headers transitively (CI had already proved they compile).

**Why:** The project is going on a resume, where every number is an invitation to be interrogated. A false "Robin Hood" claim, a test count inflated ~40×, and a green-looking suite that never exercised the flagship feature are exactly the things that turn an impressive project into a liability under questioning.

**Impact:** Suite green — **285 assertions across 28 files, 0 failures** (10,950 executions). The new integration test measures max incident = 33 people / 453:1 compression with the scenario on, versus 2 people / 9.2:1 off — so GAP 5 is now guarded by a test that proves it works on the real pipeline, not just on a fixture.

### 2026-08-25 — Scripted incident day + persistent alert correlation

**What:** Reworked the running scenario so the outcome tells a story instead of showing random wandering, and fixed the data-structures defect that made two headline results degenerate.

1. **Scenario keystone.** Added `sim::Scenario` (on by default): a cohort (~55% of tourists) is staged as a tight party ~420 m from the highest-severity restricted zone (Sonapani Waterfall Cliff) and led into it with a new `GuidedGroup` mobility model — walk to a shared destination, then mill within a tight radius. The rest keep wandering. The roam area is ~25 km across but a walker covers only a few km/hour, so a *scattered* cohort could never reach the hazard in the sim window — which is exactly why the mass incident never used to form.

2. **Correlator now keeps incidents open across ticks.** The real bug behind GAP 5 being weak: `Correlator::ingest` only clustered alerts *within a single tick's batch* and never merged a fresh alert into an already-open incident, so 33 people breaching over ~40 s produced ~33 tiny incidents, not one. It now retires incidents past their time window and folds each fresh cluster into the nearest live incident (centroid updated by a running average). The three existing correlator unit cases still pass unchanged.

3. **Synthetic filler no longer alerts.** `Zone.synthetic` flag set on the index-scaling padding; the simulator skips alert generation for those zones. They exist to grow the spatial index for the scaling benchmark, not to flood the operator — this alone removed ~10,000 spurious UNCERTAIN alerts per run.

4. **CI unblock.** `tests/ds/priority_queue_test.cpp` was missing `<string>`/`<cstdint>`; it compiled under Apple clang (libc++ transitive includes) but failed under GNU g++ on the CI runner, which was blocking the Pages deploy.

**Why:** The engine was strong but the *end result* hid it — alert correlation compressed 1.19:1 (its whole pitch is 40→1), and the Hungarian-vs-greedy dispatch gap was exactly zero on the shipped dashboard. Both were artefacts of a random-waypoint population that never converges, plus a correlator that couldn't accumulate an incident over time.

**Impact (measured):**
- Alert correlation: **1.44 → 376:1** on the demo (25,551 of 25,619 alerts absorbed into 68 incidents); on the dashboard run **77,622 alerts → 188 incidents**. The Sonapani mass incident is now a single card with **33 people** on it.
- Dispatch: Hungarian gap restored — **4,273 m saved over greedy** on the 2 h road run (was 0).
- Full suite still green (all 27 files, exit 0); the correlator test passes with the new cross-tick behaviour.

### 2026-08-24 — Zone editor: draw zones with live validation

**What:** New `web/zone_editor.html` — click to draw a hazard zone, get a live self-intersection and overlap warning (JS port of the exact C++ orient/segs_cross logic), and export GeoJSON that ZoneStore loads directly. Found and fixed two real bugs while testing: a syntax error in the finish-button handler (extra closing paren), and a view-bounds bug where the map re-fit to the in-progress draft after every click, which silently distorted shapes mid-draw (a bowtie could stop looking like one).

**Impact:** Verified end-to-end against the real C++ engine: an exported 2-zone file loads and validates OK; a self-intersecting export is correctly REJECTED with the same "self-intersecting" reason the live editor warned about.

### 2026-08-24 — QR digital ID + fully offline verification (GAP 9)

**What:** New `evidence/digital_id.hpp/.cpp` — registers a tourist identity record in the Merkle log, encodes the compact text payload a QR code would carry (index + inclusion proof), and verifies it using ONLY a cached root + the presented record, no log access, no network.

**Impact:** 17 checks: genuine IDs verify, forged/wrong/corrupted/stale-root cases are all rejected with a reason. Text payload round-trips exactly.


### 2026-08-24 — True O(n log n) sweep-line (AVL status)

**What:** Replaced the sorted-vector active set in the Shamos-Hoey sweep with a hand-written AVL-balanced BST, giving real O(log n) insert/erase/neighbour queries instead of O(n). Fixed a subtle bug this surfaced: two ring-adjacent edges meeting at a shared vertex tie exactly at that x, which can flip their recorded tree order and break later erase/neighbour lookups -- fixed by evaluating the ordering comparator a hair before the sweep position instead of exactly at it.

**Impact:** Sweep is now genuinely O((n+k) log n). Verified against Polygon::validate() on 1000+ random polygons and an O(n^2) all-pairs oracle on 300 random segment sets, all passing.


### 2026-08-24 — Real OSM roads + dispatch shows greedy-vs-optimal gap

**What:** Fetched real Shillong road network (144,090 nodes / 147,039 edges) via osm_to_roads.py; the demo now routes on it. Dispatch now targets the top ~major incidents (capped near responder count), so greedy and optimal diverge.

**Impact:** Demo shows e.g. 2,080 m saved by Hungarian over greedy, on real roads. All tests pass.


### 2026-08-24 — Per-tourist tracking in the dashboard

**What:** Click any tourist dot to track them — a panel shows their digital ID, group, live status, speed, accuracy, and position, and their trail is drawn on the map. Serialized per-tourist identity into the export.

**Impact:** Each individual tourist can now be tracked in the end product. Verified in-browser.


### 2026-08-24 — Battery-projection benchmark (GAP 7)

**What:** Added `make bench` measurement driving the adaptive sampler over an 8h trek.

**Impact (measured):** 99.1% battery saved vs continuous 1 Hz polling, at 100% near-zone recall. Writes power.csv.


---

### 2026-08-24 — Dashboard surfaces dispatch + anomalies

**What:** Added a "dispatch" overlay (responder markers + optimal responder→incident lines on the map) and new counters (anomalies, responders dispatched, greedy vs optimal travel). Fixed the export path to run dispatch (finalize()).

**Impact:** The new graph/dispatch and anomaly work is now visible in dashboard.html. Verified in-browser, no console errors.

---

### 2026-08-24 — Anomaly detection wired into the live pipeline

**What:** The simulator now runs anomaly detection each tick and raises
stationary / signal-lost / off-route alerts (with confirmation debounce). A small
fraction of tourists "collapse" (stop moving) mid-run to exercise it.

**Impact:** Anomalies now appear in a run (≈115 in the default demo) and flow into
incidents/dispatch. All tests still pass.

---

### 2026-08-23 — Real OSM roads loadable (closes the synthetic caveat)

**What:** Added `RoadGraph::save_file/load_file` (a plain-text road format) and
`tools/osm_to_roads.py`, which fetches real Shillong highways from OpenStreetMap
and writes that format. The simulator loads a roads file if given, else the grid.

**Why:** Removes the one honesty caveat in dispatch — routing can now run on real
roads, not just a synthetic grid. (Run the script online to fetch; nothing shipped.)

**Impact:** +5 checks (save/load round-trip preserves shortest paths). All pass.

---

### 2026-08-23 — Benchmarks for routing and dispatch

**What:** Added two measurements to `make bench`: A* vs Dijkstra (node
expansions) and greedy vs optimal dispatch (total travel), each writing a CSV.

**Why:** Report material — quantifies the new graph/dispatch work.

**Impact (measured):** A* expands ~77% fewer nodes than Dijkstra; Hungarian saves
6.5–15.7% travel over greedy and is never worse (200/200 layouts).

---

### 2026-08-23 — Dispatch wired into the simulator

**What:** After a run, the simulator now builds a road grid, places responders,
and assigns them to the correlator's incidents — greedy vs optimal (Hungarian)
side by side. The headless demo prints both totals.

**Why:** Makes the README's "assigns responders over a road network" claim real
in the running engine, not just in unit tests. Completes Phase 8's exit goal.

**Impact:** New Summary fields (dispatched / greedy_response_m / optimal_response_m);
all tests still pass (replay unaffected — dispatch runs after the event loop).

---

### 2026-08-23 — Alert triage/escalation + anomaly detection

**What:** Built `alert/triage` (orders alerts by urgency using the binary heap),
`alert/escalation` (fires unacknowledged-alert deadlines using the timer wheel +
hash table), and `track/anomaly` + `track/trajectory` (detects signal-loss,
stationary, and route-deviation from the GPS ping history).

**Why:** These app modules were the remaining designed stubs, and they put the
heap/wheel/hash-table structures to real use — a clean story for the report.

**Impact:** +48 checks (now 10,910 across 25 files), all passing. Each checked
against a brute-force oracle.

---

### 2026-08-23 — All remaining data structures built (batch 2)

**What:** Implemented the last 8 designed-but-stubbed structures/algorithms, each
with a test that checks it against a slow-but-obviously-correct "oracle":
- `index/kd_tree.hpp` — k-d tree for nearest-neighbour (nearest responder / nearest hazard)
- `index/geohash.hpp` — Morton/Z-order spatial index, and it serialises to a blob (offline story, GAP 6)
- `geo/sweep_line.hpp` — Shamos–Hoey sweep-line, a faster way to detect self-intersecting zones
- `sync/lamport.hpp` — Lamport clocks + offline queue + reconciler (correct event ordering across offline devices, GAP 6)
- `jurisdiction/hierarchy.hpp` — polygon nesting; find the deepest jurisdiction owning a point (GAP 11)
- `ds/hash_table.hpp` — open-addressed hash table (fast entity lookup by id)
- `ds/timer_wheel.hpp` — hashed timing wheel (alert escalation deadlines)

**Why:** These were the remaining `◻ designed` rows in the data-structures
inventory. The course is graded on hand-written structures, so finishing them
completes the core deliverable.

**Impact:** Zero designed-but-unbuilt structures remain. Test suite grew from
2,005 to **10,862 checks across 23 files**, all passing. Docs
([DATA_STRUCTURES.md](DATA_STRUCTURES.md), [ROADMAP.md](course/ROADMAP.md)) updated to
match. Committed as `ae3f946` on branch `feat/graph-dispatch-stack`
([PR #1](https://github.com/adivishall/safetrail/pull/1)).

---

### 2026-08-23 — Graph + dispatch stack built (batch 1)

**What:** Implemented the entire routing/dispatch stack, previously empty stubs:
- `ds/priority_queue.hpp` — binary min-heap (used by the routing below)
- `graph/road_graph.hpp` — weighted road graph (adjacency list) + a synthetic road-grid generator
- `graph/dijkstra.hpp` / `graph/astar.hpp` — shortest paths (A* with a map-distance heuristic)
- `graph/bipartite_match.hpp` — Kuhn's (max matching) + Hungarian (cheapest assignment)
- `dispatch/assigner.hpp` — assign responders to incidents: greedy vs provably-optimal, side by side

**Why:** This was the biggest data-structures gap — classic graded content
(graphs, Dijkstra, matching) that the project claimed but didn't have.

**Impact:** Test suite grew from 233 to 2,005 checks. Dijkstra checked against
Floyd–Warshall; A* verified to never do more work than Dijkstra; matching/
assignment checked against exhaustive search. Committed as `01bd53b`.

*Note: the road graph runs on a documented **synthetic** grid — no real
OpenStreetMap road extract ships yet (`data/osm/` is empty).*
