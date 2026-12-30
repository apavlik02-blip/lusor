---
name: notion
description: Use Notion on Android. Open the app, read the welcome screen, and handle the Chrome sign in handoff. Ask before signing in or creating an account.
keywords: [notion, notes, docs, workspace, wiki, tasks]
platform: android
app_package: notion.id
author: apavlik02-blip
---

# Notion

## Safety

Ask the user before signing in, creating an account, or continuing as a named Google account in Chrome. Never enter credentials for the user.

## Verified flows (Android emulator, signed out)

1. Open and read welcome: `phone open notion.id`, then `phone snapshot`. Welcome shows Get started and I already have an account. Pass.
2. Get started: tap Get started by text. Notion hands off to Chrome for sign up. The foreground app becomes com.android.chrome, not notion.id. Pass with quirk.
3. Back from Chrome: press back returns to the Notion welcome screen. Pass.
4. Existing account: tap I already have an account by text. Also hands off to Chrome, which may preselect a Google account and offer Continue as the user or Stay signed out. Ask before tapping either. Pass with quirk.
5. Reopen: press home, open notion.id again. Returns to the welcome screen, signed out. Pass.

## Quirks

- There is no signed out workspace. Both entry paths leave the app for Chrome. Do not keep tapping inside Notion looking for notes or search.
- After the handoff, snapshot app is com.android.chrome. Check the app field before assuming a tap failed.
- Chrome first run can show an account picker with the user name and email. Do not copy that into logs or proof. Ask the user to sign in themselves.
- Pressing back during Chrome first run can trigger a Chrome is not responding dialog with Close app and Wait. Wait, then snapshot again.
- Welcome labels are plain text with a separate button element. Tap by text works.

## Recovery

If the foreground app is Chrome, press back once to return to Notion welcome, or ask the user to finish sign in. If a not responding dialog appears, tap Wait and snapshot again. Never tap Continue as the user without explicit approval.
