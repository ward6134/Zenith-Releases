# Zenith

A study, focus and dopamine-detox app for Android, in **English and Arabic**. Zenith combines a Pomodoro timer, app blocking, habits and rewards, detox tools, a journal, leaderboards and friend chats in one small app.

**Latest version:** 4.9 · **Download:** [latest release](https://github.com/ward6134/Zenith-Releases/releases/latest)

## Contents

- [Features](#features)
- [Permissions](#permissions)
- [Privacy](#privacy)
- [Tech stack](#tech-stack)
- [Project layout](#project-layout)
- [Building and releasing](#building-and-releasing)
- [Backend setup](#backend-setup)
- [Admin tasks](#admin-tasks)
- [Known limitations](#known-limitations)
- [Changelog](#changelog)
- [Roadmap](#roadmap)

## Features

### Focus timer
- Pomodoro cycle with focus, short break and long break, with presets or custom lengths.
- Built-in and custom subjects, and your own audio files while you focus.
- Minutes, XP and coins are credited every 5 minutes, so stopping early keeps your progress.
- A large colored notification, an end-of-timer ringtone and a one-minute beep.
- An optional small floating timer over other apps.

### App blocking and limits
- Block apps during focus, keeping only the ones you allow.
- Schedules with a 24-hour view: tap whole hours, hold for minutes, or add exact times.
- Choose days and apps for each schedule. Empty, duplicate and overlapping schedules are refused.
- Daily time limits for any app.

### Habits, rewards and detox
- Habits with a chain view, quests, XP, levels, coins, streaks, freezes and badges.
- 24 wallpapers with preview and purchase confirmation.
- Challenges, daily rules, slip tracking and a 60-second urge-surf breathing exercise.

### Journal and study log
- Guided or freestyle journal with mood and history.
- Study calendar, weekly chart, daily average, best day and all-time total.

### Leaderboards
- Private groups with invite codes, ranked by day or week.
- One-tap group chat for a leaderboard.
- People inactive for 14 days are removed.

### Friends and chats
- Name search that works with emojis and fancy letters.
- Profiles with level, XP, streak and study time, plus online status.
- Direct and group chats with swipe to reply, copy, forward, unsend and delete for me.
- Group picture, name, description, admins and settings.
- Chat backgrounds, bubble colors and study cards.
- Message notifications.

### Account, look and updates
- Email accounts with cloud sync. Journal sync is optional.
- Themes, colors, fonts, wallpapers or your own photo, with picture cropping.
- Full right-to-left Arabic, and a tablet sidebar option.
- A popup announces new versions.

## Permissions

| Permission | Why it is needed |
|---|---|
| Internet | Account, sync, leaderboards, chats and updates |
| Notifications | Timer alerts and messages |
| Foreground service, wake lock | Timer, music and blocking |
| Start after restart | Restores schedules and limits |
| Vibrate | Session alerts |
| Usage access (optional) | Blocking and limits |
| Display over other apps (optional) | Block screen and floating timer |

## Privacy

- Chats are **not end-to-end encrypted**. Whoever runs the server can read them.
- Message notifications pass through Google's servers.
- Synced journal entries are stored as **plain text**.
- Signed-in users can find you by name and see your basic stats.
- The developer is an admin in any group chat they belong to.
- Blocking rules and chat styles stay on your device.

## Tech stack

- Kotlin, Jetpack Compose, Material 3, Hilt, DataStore
- Supabase (accounts, PostgreSQL, one Edge Function)
- Firebase Cloud Messaging
- Minimum Android 8.0 (API 26), target API 34

## Project layout

| Item | Purpose |
|---|---|
| `zenith.zip` | App source |
| `apply_overrides.py`, `overrides/` | Project settings added at build time |
| `zenith.keystore` | Signing key for release builds |
| `.github/workflows/` | Debug and release builds |

Source folders inside `app/src/main/java/app/zenith/`: `ui`, `game`, `timer`, `net`, `push`, `journal`, `music`.

## Building and releasing

1. `overrides/en.xml` holds `supabase_url`, `supabase_key` (publishable key only), `update_repo` and the four `push_*` values from `google-services.json`.
2. Upload the new `zenith.zip`, then wait for the release build in **Actions**.
3. Test the APK.
4. In `Zenith-Releases`, create a release tagged with the version, attach the APK and write the changes: English, a line with `---`, then Arabic.

## Backend setup

The initial database script is not part of this repository. Later updates, in order:

`zenith_database_update.sql` (3.9), then the `4.4`, `4.5`, `4.6`, `4.8` and `4.9` files.

For notifications:

- Deploy `zenith_push_function.ts` as an Edge Function named `push`, with **Verify JWT** off.
- Add the Firebase private key file as the secret `FIREBASE_SERVICE_ACCOUNT`.
- Set the function's address in `public.push_config`.

Never upload the Firebase private key to the repository.

## Admin tasks

Run these in the Supabase SQL Editor.

**Reset a password** (only when the person asks):

```sql
update auth.users
set encrypted_password = extensions.crypt('TEMP-PASSWORD', extensions.gen_salt('bf'))
where email = 'friend@example.com';
```

They should change the temporary password right away.

**Make yourself developer admin:**

```sql
insert into public.app_admins
select id from auth.users where email = 'you@example.com'
on conflict do nothing;
```

## Known limitations

- App blocking can be switched off inside Zenith, so it isn't a strict lock.
- Floating windows may get around blocking.
- Battery savers can stop the timer, blocking or notifications. Set Zenith to **Unrestricted**.
- If Android closes the app, the countdown resets. Credited minutes are kept.
- No photos, voice messages or videos yet.

## Changelog

- **4.9** — Message notifications.
- **4.8.5** — Lower battery and data use, smoother chats.
- **4.8.1–4.8.4** — New blocking page, hour boxes, minute picker, schedule checks and delete.
- **4.8** — Scheduled blocking, app limits, inactive leaderboard cleanup.
- **4.7** — Ringtone, one-minute beep, floating timer.
- **4.6** — Group admins and settings, forwarding, unsend, swipe to reply.
- **4.5** — Group details, leaderboard chats, deleting chats, replies.
- **4.4** — Profiles and online status.
- **4.3** — Chat styles, study cards, picture cropping.
- **4.2** — App blocking during focus, keyboard fix.
- **4.1** — Update popup, new timer notification.
- **4.0** — Cleaner design.
- **3.8–3.9** — Friends, chats, search, wallpaper preview.

## Roadmap

- Photos, voice messages and video
- Encrypted journal sync
