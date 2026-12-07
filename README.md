# Airline Manager 4 — Master Suite (HOSS)

Unified Tampermonkey suite for Airline Manager 4 (PC / Android / iPhone browser).  
Current build: **v2.228** (`AM4 PERFECT MASTER SUITE.js` / `.txt` — same script).

### Auto-update (Tampermonkey)
Once installed **from this repo’s raw URL** (or any install that keeps the script headers), Tampermonkey can pull new versions automatically:
- The script declares `@updateURL` / `@downloadURL` pointing at [`AM4 PERFECT MASTER SUITE.js` on GitHub](https://raw.githubusercontent.com/Hossdaboss405/Airline-Manager-4-autobot-Master-Suite/main/AM4%20PERFECT%20MASTER%20SUITE.js).
- Each release **must bump** `@version` (and `AM4_SUITE_VERSION`) or Tampermonkey will ignore the file.
- Checks are **periodic** (often daily), not instant — users can force **Dashboard → Check for userscript updates**.
- Copy-paste installs that stripped the header, or old installs from before `@updateURL` existed, **will not** auto-update until reinstalled once from the raw URL above.

**Turn this on in Tampermonkey (required):**
1. Click the Tampermonkey icon → **Dashboard**.
2. Open the **Settings** tab.
3. Find **Userscript updates** (sometimes labeled Update / Check interval).
4. Enable / check the option for **automatic updates** (and **automatic installation** of updates if shown as a separate button/checkbox — e.g. “Auto update mode” / “Install updates automatically”).
5. Set the check interval to something reasonable (e.g. Every day, or Every 12 hours).
6. Optional: Dashboard → **Check for userscript updates** once to pull the latest build immediately.

Without that Tampermonkey checkbox enabled, GitHub releases will sit unused until you update manually.

### Mobile phones & 24×7 running (important)
**Yes — today the suite only runs while the Airline Manager page is loaded in a browser tab.** There is no way for a normal Tampermonkey userscript to keep working after the OS kills the browser or fully suspends it. Asking someone to leave their phone unlocked on that tab 24/7 is **not** a reasonable requirement.

| Setup | Realistic? | Notes |
| --- | --- | --- |
| **PC / mini-PC / old laptop left on** | Best | Leave Chrome/Firefox open on AM4; suite silent-audio keep-alive helps if the tab is in the background |
| **Cheap Windows/Linux VPS or always-on home PC** | Best for “set and forget” | Same as PC; this is what power users should use for overnight |
| **Android phone (Firefox + Tampermonkey)** | Partial | Can survive *some* backgrounding with keep-alive + battery exemptions; **screen-off / Doze often still pauses it** |
| **iPhone / iPad** | Poor | Background JS is aggressively frozen; not suitable for unattended 24×7 |

**What the suite already does to help:**
- Silent looping audio keep-alive while any main automation (or Build/Rebuild Auto-run) is on — browsers are less likely to freeze a tab that is “playing media”
- Heartbeat + wake-on-focus so queues catch up when you reopen the tab
- Quiet hours so the account can stay idle overnight on purpose

**What phones still cannot do reliably:**
- Run with the screen off and the browser fully backgrounded for hours (Android Doze / iOS will throttle or kill it)
- Run with the browser completely closed (no Tampermonkey process = no script)

**Practical recommendation:** use a **plugged-in PC or mini PC** (or a small cloud desktop) for unattended Auto-Depart / Rebuild overnight. Use the phone for checking status and light control, not as the 24×7 host. On Android, if you still try phone hosting: Firefox + Tampermonkey, disable battery optimization for Firefox, keep the AM4 tab open, tap once after load so keep-alive audio can start, and expect gaps when the OS sleeps.

A true “closed phone, still automates” product would need a **server-side bot** (not a page userscript). That is a different architecture and is not what this Tampermonkey suite is.

Please note that this bot is against the Terms of Service of the game and its use may result in your account being banned. Use at your own risk.

## Usage

This suite automates and assists the following. Turn on only what you want from the control bar and ⚙ Settings.

### Control bar & settings
- [x] Toggles for Auto-Depart, Auto-Buy Specs (fuel/CO₂), Auto-Buy Marketing, Auto-Repair, Auto-Check
- [x] Sidebar / ⚙ settings panel for thresholds, timings, multipliers, campaigns, spend guards, and more
- [x] Easy or Realism ticket formulas; Scheduled (Y/J/F or cargo) or Charter (Y/J only)
- [x] Device UI mode: Auto / PC / Android / iPhone
- [x] All suite windows draggable + collapsible (positions remembered) + dock
- [x] Collapsible financial overlay + randomized timing jitter
- [x] Optional restore of toggles after a reload
- [x] Acting-tab lock so only one browser tab mutates the game
- [x] 📊 Status tab with live module state + persisted action log
- [x] Desktop alerts + optional Discord webhook (needs-attention / cash / wear)
- [x] Backup / restore of settings and queues (local)

### Depart, prices & staff
- [x] Depart all ready planes (full gate queue, multi-batch)
- [x] Autoprice on new routes: pax Y/J/F ×1.1 / ×1.08 / ×1.06 rounded down to the dollar; cargo Large/Heavy ×1.1 / ×1.08 to the cent; charter Y/J ×1.1 / ×1.08 rounded down to the dollar
- [x] Price audit on landed aircraft before depart (optional background pass) — raises underpriced and lowers overpriced tickets to Auto × your multipliers
- [x] Configurable route cost index (0–200) for contribution / income tradeoffs
- [x] Predicted alliance contribution hints on routes / strategies
- [x] Auto staff morale (min-salary dance for Pilots, Crew, Engineers, Technicians — only roles below 100%)

### Fuel, CO₂, marketing & hubs
- [x] Buy fuel at low price (threshold + cash reserve + per-cycle spend cap)
- [x] Buy CO₂ quotas at low price (same guards)
- [x] Auto-start marketing campaigns (per-type strength/duration; never auto-buys points campaigns by default)
- [x] Hard spend guards (never-spend-points, daily/per-cycle caps, cash reserve, aircraft order caps)
- [x] Auto hub lounge repair (wear threshold configurable)
- [x] Auto hub catering purchase when missing (duration/amount configurable)

### Maintenance
- [x] Launch A-checks for planes below your hour threshold (default-style: below 250h, configurable)
- [x] Auto-repair planes above your wear threshold (configurable, e.g. 20%)
- [x] Per-plane repair from the Maintenance Plan Repair button (`maint_plan_do.php?type=repair&id=`)
- [x] Auto-Check / Auto-Repair skip aircraft currently in a Rebuild queue
- [x] Quiet hours (idle overnight — schedulers skip mutations)

### Research Explorer (🔎)
- [x] Strategy panel: flights/24h (N) drives distance bands for Explorer + Rebuild + Buy
- [x] Scan hubs / countries for routes in the chosen strategy band
- [x] Demand÷N seat packing; **fill gate ≥90%** using demand alone (empty padding does not count)
- [x] Pax (Y/J/F) and cargo (Large/Heavy) scoring; runway + distance filters
- [x] ★ longest-in-band routes sorted first; already-built detection
- [x] Results table shows daily demand and ÷N per flight next to seat config
- [x] One-click Build from Explorer results
- [x] On-screen account balance updates after buys / routes / rebuilds (no full page refresh needed)
- [x] Turbo scan (parallel countries + low throttle) optional
- [x] Hub capacity planner (suggest buys from remaining ★ routes)
- [x] Candidate hubs (score airports you don’t own yet)

### Auto-Build & Fleet (✈)
- [x] One-click Auto-Build from Explorer (order → configure → modify → route)
- [x] Cargo-aware Auto-Build / Modify / Build Route (correct Large/Heavy loads and tickets)
- [x] Fleet Assistant: fleet state, manual capped buyer, manual route builder
- [x] Separate 🔧 Modify panel (seats + CO₂/Speed/Fuel; parked and routed; every owned type; cargo reconfigure)
- [x] Delivery watch: after delivery mods, optional auto-route from Explorer remaining
- [x] Seat rebalance for at-base planes (refresh seats from live demand, no reroute)
- [x] Sell by type (ground then sell; optional keep-selling as planes land)
- [x] Replace a type flow (sell / reorder / route assistance)
- [x] Route health check (band/stack report in the log)
- [x] Best hub purchase suggestions (highlighted country + airport)

### Strategy Rebuild (🔄)
- [x] Move existing aircraft between flight-frequency strategies (From → To)
- [x] **To** capped at Strategy panel N (e.g. 4×) — never rebuild to a denser target than selected
- [x] **From** can be a single strategy or **All denser than To** (e.g. S7+S12 → S4 in one Analyse)
- [x] Same demand-fill bar as Explorer (≥90%); only missing CO₂/Speed/Fuel are installed — already-present upgrades are kept
- [x] Renames aircraft to the new dest ICAO on route create (`FCBB`, or `FCBB-1` / `-2` / `-3`… if taken)
- [x] Only the aircraft type selected in the suite; only when that plane is on the ground at its own hub
- [x] Multi-hub Analyse, review checkboxes, queue, Auto-run / overnight Auto-run / auto-queue after Analyse
- [x] Fleet re-read (⟳) from the game; recovery tool for grounded aircraft of the selected type
- [x] Range check allows Fuel −10% bump before create, then checks real kilometres after mods

### Overlay & alliance
- [x] Financial metrics overlay (net income, avg fuel/CO₂ spend; starts with the script)
- [x] Alliance contribution/day in the overlay + C/F (contribution per flight)
- [x] Alliance weekly report: weekly delta or live snapshot (🤝)

### Editions
- [x] **One unified script** for PC / Android / iPhone — install **one** copy only (`.js` or `.txt` content is identical)
- [x] Files in this repo: `AM4 PERFECT MASTER SUITE.js`, `AM4 PERFECT MASTER SUITE.txt`, and `AM4 MASTER SUITE CROSS-PLATFORM (PC Android iPhone).js`

## Installation
How to install (beginner guide)
This script runs on Airline Manager 4 in a desktop or mobile browser. The easiest method is Tampermonkey.

1. Install Tampermonkey
Open your browser (Chrome, Edge, Firefox, Brave, Opera, Safari with userscript support, etc.).
Install Tampermonkey:
Chrome / Edge / Brave
Firefox
Pin the Tampermonkey icon to your toolbar so it’s easy to find.
2. Enable “Allow User Scripts” (required on Chrome / Chromium)
On newer Chrome-based browsers, Tampermonkey will not run scripts until this is on:

Click the puzzle piece (Extensions) in the toolbar → find Tampermonkey → click the 3 dots → Manage extension
(or go to chrome://extensions and click Details under Tampermonkey)
Turn ON:
Allow user scripts
Allow access to file URLs (optional, not required for the live game)
If Tampermonkey asks for permissions for airlinemanager.com, click Allow.
Without Allow user scripts, the suite will not load even if the script is installed.

3. Install this suite into Tampermonkey
Option A — Copy & paste (easiest)
Open [`AM4 PERFECT MASTER SUITE.js`](https://github.com/Hossdaboss405/Airline-Manager-4-autobot-Master-Suite/blob/main/AM4%20PERFECT%20MASTER%20SUITE.js) (or the `.txt`) and click **Raw**.
Press Ctrl+A, then Ctrl+C (Mac: Cmd+A, Cmd+C).
Click the Tampermonkey icon → Create a new script…
Delete everything in the editor.
Paste the script (Ctrl+V / Cmd+V).
Click File → Save (or Ctrl+S / Cmd+S).
Option B — Import from URL
Copy this raw URL:

https://raw.githubusercontent.com/Hossdaboss405/Airline-Manager-4-autobot-Master-Suite/refs/heads/main/AM4%20PERFECT%20MASTER%20SUITE.js

Click the Tampermonkey icon → Dashboard.

Open the Utilities tab.

Under Import from URL, paste the URL → Install.

Confirm install when prompted.

4. Run it on Airline Manager 4
Go to https://www.airlinemanager.com/ and log in.
Hard-refresh the page (Ctrl+Shift+R / Cmd+Shift+R).
You should see the suite UI (control bar, toggles, ⚙ settings, etc.).
Console should log: `AM4 Suite v2.213 starting.` (version number matches the installed build).
Turn on only the features you want.
Open 📊 Status for the action log of what the bot is doing.
If nothing appears:

Confirm Allow user scripts is enabled (step 2)
Confirm the script is Enabled in the Tampermonkey dashboard
Refresh Airline Manager again
Make sure only one copy of the suite is installed (duplicates can block each other)
Option C — Chrome DevTools snippet (no Tampermonkey)
Use this only if you cannot use Tampermonkey. It does not auto-run after refresh; you must run the snippet each session.

On your phone, enable Airplane mode, open the AM4 app, and wait for the network error that shows a link.
On desktop Chrome, open that same link and log into the game.
Press F12 → open Sources → Snippets.
Click + New snippet, paste the full script, press Ctrl+S to save.
Right-click the snippet → Run.
Use the suite toggles as normal. To watch logs, open the Console tab.
Quick checklist
Tampermonkey installed
Allow user scripts enabled
Script installed and Enabled
Airline Manager page refreshed
Suite UI visible (`AM4 Suite v… starting.` in console)
Desired toggles turned on

## Notes
I’ve had it running for months with no bans.
Keep the suite updated from this repo when new versions ship (both `.js` and `.txt` are the same build).

## Disclaimer
The use of this bot is against the Terms of Service of Airline Manager 4. 
While efforts have been made to ensure the safety and reliability of this bot, the creator of this bot cannot be held responsible for any damages or [consequences] that may arise from its use.

Use this bot at your own risk and for educational purposes.

