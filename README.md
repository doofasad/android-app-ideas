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
