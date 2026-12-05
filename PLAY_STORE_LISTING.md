# Google Play Store Listing — Todo App

Ready-to-paste metadata, descriptions, release notes, and Play Console checklist for **Todo App**.

---

## 1. App Identity & Build Details

| Field | Value |
|---|---|
| **App Name (Launcher / Manifest)** | `Todo App` |
| **Play Store Title (max 30 chars)** | `Todo App` *(or `Todo App: Prayer & Day Planner` — 30 chars)* |
| **Package Name / Application ID** | `com.innovexa.todo_app` |
| **Version Name** | `2.1.0` |
| **Version Code** | `3` (`pubspec.yaml`: `2.1.0+3`) |
| **Signed Release Bundle (`.aab`)** | `build/app/outputs/bundle/release/app-release.aab` |
| **Min SDK / Target SDK** | Configured via Flutter (`minSdk` 21+ / Flutter targetSdk) |
| **Developer / Support Email** | `innovexa.technologies01@gmail.com` |
| **Primary Category** | Productivity |
| **App Type** | App |
| **Pricing** | Free (No Ads, No In-App Purchases) |
| **Offline Support** | 100% Offline (no account, no login, no server) |

---

## 2. Short Description (Max 80 Characters)

```text
Plan your day around prayer times with Roman Urdu smart input, habits & focus.
```
*(78 characters)*

---

## 3. Full Description (Max 4,000 Characters)

```text
Plan your day naturally around daily prayer times — in both English and Roman Urdu — completely offline and private.

Todo App is a clean, distraction-free daily planner built for people who want to organize tasks, habits, and deep work around Fajr, Zuhr, Asr, Maghrib, and Isha without accounts, ads, or internet tracking.

KEY FEATURES

1. Plan Around Prayer Times
• Visual Day Arc from Fajr to Isha showing your progress through the day.
• Group and schedule tasks directly around prayers (e.g., "After Fajr", "After Maghrib", "After Isha").
• Built-in offline prayer time calculation (Karachi method) for 15 Pakistani cities including Karachi, Lahore, Islamabad, Rawalpindi, Faisalabad, Multan, Peshawar, Quetta, Hyderabad, Sialkot, Gujranwala, Bahawalpur, Sargodha, Abbottabad, and Muzaffarabad.
• Supports both Hanafi and Shafi/Maliki/Hanbali Asr calculation.
• Can be toggled off anytime if you prefer standard time-only planning.

2. Smart Typing in Roman Urdu & English
• Type naturally and watch dates, times, prayers, lists, tags, priorities, repeats, and energy levels highlight live as you type:
  - "kal shaam 6 baje gym #health !high"
  - "Maghrib ke baad call mom"
  - "sadhe 4 baje meeting tomorrow"
  - "juma 2pm report @Work weekly"
• Supports Urdu weekday names (Peer, Mangal, Budh, Jumeraat, Juma, Hafta, Itwar), time phrases (subah, dopahar, shaam, raat, kal, parso), and quick-pick chips.

3. Today, Top 3 & Brain Dump
• Highlight your "Today's top 3" priorities so the most important work gets done first.
• Quick-add sheet with smart templates, subtasks/steps, repeat schedules, effort levels, and duration estimates.
• Brain Dump mode to capture many tasks at once in plain lines.
• Old/stale task review helper to reschedule or clean up overdue items.

4. Weekly Planner & Time Blocks
• 7-day strip showing how busy each day is at a glance.
• Timeline view with prayer lines and empty time slots — tap any open slot to schedule a task.

5. Daily Habits & Streaks
• Track check-off habits (e.g., Namaz on time, Read 10 pages, Quran) and counter habits (e.g., 8 glasses of water).
• Built-in habit ideas, streak counter, and 7-day history.

6. Flexible Focus Timer
• Custom focus timer from 1 to 180 minutes with quick presets (15, 25, 45, 60, 90 min) and + / - adjustments.
• Short break and long break modes, linked directly to any task, with completed focus minutes tracked in your daily stats.

7. Evening Review & Weekly Insights
• Daily summary of completed tasks, focus minutes, and habits.
• Mood check-in, one-line daily journal note, and one-tap carry-forward for unfinished tasks.
• Last 7 days completion chart, completion rate, best productive hour, and breakdown by list.

8. Private, Offline & Customizable
• 100% offline: no sign-up, no cloud server, no analytics, and no ads.
• Export your full data as JSON anytime or delete all data in one tap from Settings.
• Light, Dark, and System (Auto) themes with custom lists and profile avatar/photo options.
```
*(3,046 characters)*

---

## 4. Release Notes / What's New (Max 500 Characters)

```text
Todo App v2.1.0 (Build 3)
• Cleaner, faster offline experience with Light, Dark, and Auto themes.
• Smart Roman Urdu & English task parser with live keyword highlighting.
• Prayer-time Day Arc and "After Prayer" scheduling for 15 cities (Hanafi & Shafi Asr).
• Today's Top 3, Brain Dump, Weekly Planner, Habits tracker, Focus Timer (1–180 min), and Evening Review.
• 100% private local storage with JSON export and zero ads or tracking.
```
*(448 characters)*

---

## 5. Store Assets & Links Checklist

| Item | Path / Value | Status / Notes |
|---|---|---|
| **App Icon (512×512 PNG)** | `store_assets/app_icon_512.png` | Ready in repo |
| **Feature Graphic (1024×500 PNG)** | `store_assets/feature_graphic_1024x500.png` | Ready in repo |
| **Phone Screenshots (9:16, min 2–8)** | Capture `1080×1920` from device/emulator | Recommended: Today, Quick Add (Roman Urdu), Planner, Habits, Focus, Review |
| **Privacy Policy HTML** | `docs/privacy-policy.html` | Host on GitHub Pages / HTTPS URL and paste URL in Play Console |
| **Signed `.aab` Bundle** | `build/app/outputs/bundle/release/app-release.aab` | Built & verified (`upload` key) |

---

## 6. Play Console Data Safety & Permissions Reference

- **Does your app collect or share any required user data types?** → **No**
- **Is all data stored only locally on device?** → **Yes** (tasks, lists, habits, reviews, settings, and optional profile picture are saved locally on the phone).
- **Ads / Analytics:** None.
- **Note on `AndroidManifest.xml` permissions:** The manifest currently declares `POST_NOTIFICATIONS`, `RECEIVE_BOOT_COMPLETED`, `VIBRATE`, `RECORD_AUDIO`, and `READ_CALENDAR` (from earlier app templates), while the active `v2.1.0` app runs completely offline and only opens the camera/photo gallery via `image_picker` if the user chooses a profile photo. If you do not plan to use mic/calendar/notifications in `v2.1.0`, you can remove unused permissions from `android/app/src/main/AndroidManifest.xml` before future uploads so Play Console asks fewer permission questions.
- **Note on `docs/privacy-policy.html`:** Line 160–162 currently lists `solutionsa638@gmail.com` / `AI Solutions`, whereas in-app `MeScreen` / `PrivacyScreen` lists `innovexa.technologies01@gmail.com`. Update `docs/privacy-policy.html` to match `innovexa.technologies01@gmail.com` before hosting it for Play Store review.
