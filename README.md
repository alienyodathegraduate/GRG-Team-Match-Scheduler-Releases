# GRG Team Match Scheduler

Android APK distribution for the independent GRG Team Match Scheduler.

This repository contains **APK releases only**. It does not contain the application source code.

## Download

Open the [Releases](https://github.com/alienyodathegraduate/GRG-Team-Match-Scheduler-Releases/releases) page and download the APK attached to the latest release.

## What the app does

GRG Team Match Scheduler helps a GuruShots team member plan JOIN actions for current and upcoming Team Matches.

- Displays the signed-in account's team and available Team Matches.
- Supports scheduling a JOIN for a selected running challenge.
- Scans the account's personal active-challenge list for eligible upcoming matches.
- Lets the user enter TUE (time remaining until the challenge closes) and calculates the planned JOIN time.
- Shows scheduled upcoming Team Matches and allows an individual schedule to be cancelled.

## Upcoming Team Match scan

The Scan 10 build uses one personal challenge list:

1. Reads the account's active challenges using get_my_active_challenges.
2. Refreshes those same challenge records using get_my_active_challenges_update.
3. Keeps the original list if the refresh request fails.
4. Filters out Flash challenges and challenges that do not close within the next 24 hours.
5. Sorts eligible challenges by closing time and displays them for scheduling.

The user selects the currently running Team Match (or the automatic option when available), enters TUE, and chooses **SCHEDULE JOIN**. TUE means the time remaining until the selected challenge closes, for example 05:35.

The app calculates the JOIN time from the challenge closing time and the entered TUE. If that time would fall before the selected current Team Match ends, the planned JOIN is moved to two minutes after that match ends. The scheduled items are shown in the upcoming schedule list and can be cancelled individually.

## How to use

1. Install the APK on an Android device.
2. Open the app and sign in to GuruShots.
3. Make sure the account belongs to the intended GuruShots team.
4. Check that the dashboard displays the team and its Team Matches.
5. For a future match, open **UPCOMING TEAM MATCHES** and tap **SCAN UPCOMING MATCHES**.
6. Select the appropriate current Team Match, enter TUE for an eligible challenge, and tap **SCHEDULE JOIN**.
7. Review planned JOIN times in **SCHEDULED UPCOMING MATCHES**.

Android may require permission for alarms and reminders / exact alarms so scheduled actions can run at the requested time. Grant the requested permission when prompted. Keep the app installed and do not force-stop it if you expect scheduled actions to run.

## Important notes

- The scan lists non-Flash personal challenges closing within the next 24 hours; it does not list every challenge without a time limit.
- The user must be signed in to GuruShots and have access to the relevant team.
- Scheduling depends on GuruShots services, account access, Android background execution, and the required alarm permissions.
- This is an unofficial independent utility. Use it at your own discretion.

## APK integrity and signing

The Scan 10 APK is distributed as received, without rebuilding, modifying, or re-signing it. Its original APK signature is preserved.

- APK SHA-256: 1c39535745594631b811a9c6f3c7be52612209b9b1be3bbce62768757bdaf45a
- Signing certificate SHA-256: DD:68:E4:D0:7A:4B:A7:DC:A2:6B:D7:94:5E:03:FE:CC:90:CC:98:23:FB:F5:8E:AB:61:97:E4:F3:38:92:51:5E

Android only permits an in-place app update when the installed app and the update are signed with compatible signing certificates. If Android reports a signature conflict, do not uninstall an existing installation unless you are prepared for its local app data to be removed.

## Disclaimer

GRG Team Match Scheduler is an independent, unofficial project. It is not affiliated with, associated with, sponsored by, endorsed by, or officially connected to GuruShots. GuruShots names and trademarks belong to their respective owners.
