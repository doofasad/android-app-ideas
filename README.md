# Android App Ideas

## 1. QuietHours — Context-Aware Focus & Notification Digest
- **Category:** Digital Wellbeing / Productivity
- **Problem:** Constant notifications break focus, while standard Do Not Disturb is all-or-nothing and causes anxiety about missing urgent alerts.
- **Target Audience:** Students, remote workers, and professionals dealing with notification fatigue.
- **Core Features:**
  - Intercepts non-urgent notifications during scheduled focus blocks or specific locations.
  - Groups silenced alerts into a clean, summarized digest delivered at break times.
  - Smart exceptions for repeated calls, VIP contacts, or urgent keywords (e.g., "OTP", "emergency").
- **Key Android Capabilities:** `NotificationListenerService`, `WorkManager`, Geofencing / Location APIs.

---

## 2. SkillSprint — 5-Minute Micro-Habit & Skill Builder
- **Category:** Education / Habit Building
- **Problem:** People want to learn new skills or build habits, but traditional courses feel too long and overwhelming for busy schedules.
- **Target Audience:** Commuters, lifelong learners, and users looking to replace mindless scrolling with productive micro-sessions.
- **Core Features:**
  - Bite-sized, interactive 5-minute daily challenges across user-selected tracks (coding syntax, vocabulary, mental math, etc.).
  - "Replace the Scroll" app-launch trigger that nudges users with a 2-minute sprint when opening distracting apps.
  - Streak tracking, offline-first progress, and adaptive difficulty.
- **Key Android Capabilities:** `UsageStatsManager`, Accessibility Services, Home/Lock Screen Widgets, `Room` (offline DB).

---

## 3. Breakthrough — Smart Silent Mode That Knows When to Ring Anyway
*(Source: WABI AI Agent)*
- **Category:** Digital Wellbeing / Utility
- **Problem:** Android's Do Not Disturb is all-or-nothing—important calls get silenced when it's on, and every marketing call or group ping rings through when it's off. Built-in phone modes don't solve the repeated-caller problem (e.g., a family member calling twice in three minutes during an emergency).
- **Target Audience:** Heavy phone users who miss urgent calls in silent mode or constantly toggle DND manually.
- **Core Features (v1):**
  - **VIP Breakthrough:** Calls from chosen contacts always ring, even in focus mode.
  - **Repeat-Call Breakthrough:** If the same number calls again within a set window (e.g., 2 calls in 3 minutes), the second call rings through.
  - **Schedule & Calendar Automation:** Auto-enable focus mode for picked hours or calendar events.
  - **Manual Modes:** One-tap Focus, Sleep, or Meeting modes with auto-return to normal after a chosen duration.
  - **Breakthrough Log:** History list showing silenced vs. breakthrough calls and the rule matched.
- **First Version Screens:** Home (current mode, recent blocks/breakthroughs, next auto change), Rules (5 switches with 1 setting each), VIP Picker (contacts with star toggle), History, Permissions Page (DND access, call detection, battery exemption).
- **Monetization:** Free (3 rules, 5 VIP contacts); Pro at ₹149 one-time (unlimited rules/VIPs, calendar automation, >7-day history).
- **Build Notes & Risks:**
  - Kotlin + local DB, offline-first, no server/account. ~2–3 weeks for working v1, 4–6 weeks with polish.
  - Platform risks: Special DND permission, OEM variations in call-screening APIs, and aggressive OEM battery savers killing background processes.
- **Validation:** Interview 15–20 heavy phone users about the last time silent mode caused a missed important call; test on a daily-driver phone for 2 weeks to uncover OEM/battery issues.

---

## 4. PocketReplay — Save the Last 60 Seconds, After It Happens
*(Source: WABI AI Agent)*
- **Category:** Utility / Audio Capture
- **Problem:** Incidents (roadside arguments, shop disputes, shouted vehicle numbers) happen suddenly; traditional recorders only help if you pressed record beforehand.
- **Target Audience:** Commuters, everyday users wanting on-demand retrospective audio capture.
- **Core Features (v1):**
  - **Guard Mode:** Manual on/off switch (optionally 1-hour timed) with a persistent notification; maintains a rolling 60-second mono audio buffer in RAM only (overwrites continuously, nothing saved to disk).
  - **Quick Save:** Save via Quick Settings tile (`Save Last 60s`), home-screen widget, or notification action.
  - **Quick Label Sheet:** Tag saved clip (Argument, Accident, Shop, Other) + optional one-line note (1-tap skippable).
  - **Saved Clips List:** Playback, share, delete, and optional 30-day auto-delete.
  - **Privacy-First Design:** RAM-only buffer until saved; clear upfront notice on local recording laws.
- **First Version Screens:** Home (guard toggle, buffer length, battery note, last clip), Quick-Settings Setup Guide, Save Sheet, Clips List, Permissions & Battery Page.
- **Monetization:** Free (60-second buffer & saved clips); Pro at ₹149 one-time (3-minute buffer, custom labels, auto-delete options).
- **Build Notes & Risks:**
  - RAM buffer is lightweight (a few MBs for mono audio), but Android restricts always-on microphone foreground services and Google Play requires policy justification for the microphone foreground-service type.
  - Battery drain from continuous buffering requires Guard Mode to be an intentional session, not always-on; measure drain over a 2-hour session early.
- **Validation:** Prototype the buffer + Quick Settings tile first and test with 10 people during commutes/market trips for a week to check if real saves happen and if battery drain is acceptable.

