---
name: android-settings
description: Navigate Android Settings to read network, storage, apps and sound state. Use when the task involves checking device settings or finding a settings screen.
keywords: [settings, network, storage, apps, sound, display]
platform: android
app_package: com.android.settings
author: apavlik02-blip
---

Open the app with `phone open com.android.settings`, then run `phone snapshot`.

Read the screen with full `phone snapshot`. Do not rely on `phone snapshot -i` or `phone read -i` in Settings: interactive rows can print as unlabeled views, while the full snapshot shows the row titles and summaries.

Tap rows by visible text, for example `phone tap --text "Network & internet"`. Take a fresh snapshot after every tap. Use `phone press back` to return to the main list.

Useful read only paths:

- Network state: tap "Network & internet". Read Internet, SIMs, Airplane mode, Hotspot & tethering, Data Saver, VPN and Private DNS from the snapshot.
- Storage state: tap "Storage". Read used and total space plus the Apps, Images, Videos, Audio, Games, Documents and Other rows.
- Apps state: tap "Apps". Read All apps count, Default apps, Assistant, Screen time, Unused apps and Special app access.
- Sound state: tap "Sound & vibration". Read Media, Call, Ring, Notification, Alarm and Assistant volume rows. Do not move sliders unless the user asked for a volume change.

Traps:

- Settings can show an app not responding dialog after a tap. Snapshot first. Tap "Wait" once if the dialog offers it. If Settings stays frozen, tap "Close app", reopen `com.android.settings`, and snapshot again. Reopening can resume the last settings screen instead of the main list, so verify the title before tapping.
- A text tap can fail with `not_found` when the row is below the fold or the app resumed a sub screen. Snapshot, scroll if needed, then tap the exact visible label.
- Ask the user before changing toggles, sliders, defaults, permissions, network options or app data. Reading state needs no change.
