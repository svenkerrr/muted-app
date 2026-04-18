# Privacy Policy — Muted

**Last updated:** 2026-04-18
**App:** Muted (`com.muted.app`)
**Developer:** Sven de Wijk (muted-app)
**Contact:** sdwijk91@gmail.com

---

## TL;DR

Muted runs entirely on your device. We do not collect, transmit, sell, or
share any personal information. There is no analytics, no tracking, no
advertising SDK, and no remote server.

## What data Muted handles

Muted stores the following data **locally on your device only**:

- The list of apps installed on your device (read via Android's standard
  `PackageManager` API).
- App usage time, retrieved from Android's `UsageStatsManager`, used solely
  to enforce the daily limits you configure inside Muted.
- The list of websites you choose to block or limit, and the URLs visible
  in your browser's address bar (read via Android's Accessibility Service)
  to determine whether the current page should be blocked.
- Your in-app preferences (chosen strictness mode, dock shortcuts,
  redirect URL).

This data **never leaves your device**. It is stored in Muted's private
SharedPreferences and Room SQLite database, both of which are accessible
only to the Muted app.

## What Muted does NOT do

- We do not collect personal information.
- We do not collect device identifiers (advertising ID, Android ID, etc.).
- We do not transmit any data over the internet.
- We do not include any third-party SDKs for analytics, crash reporting,
  or advertising.
- We do not share any data with third parties.
- We do not log the contents of pages you visit — only the URL of the
  page you are currently viewing is read, and only for the purpose of
  comparing it against your own block list.

## Permissions Muted requests, and why

| Permission | Why Muted needs it |
|---|---|
| `QUERY_ALL_PACKAGES` | To show the list of installed apps you can launch from Muted. |
| `PACKAGE_USAGE_STATS` | To detect which app is currently open so daily app-time limits can be enforced. |
| `FOREGROUND_SERVICE` | To keep the usage tracker alive in the background. |
| `POST_NOTIFICATIONS` | To show the persistent "Muted is active" notification required by Android for foreground services. |
| Accessibility Service | To read the URL bar of your browser, so Muted can detect blocked websites and either redirect you to a safe page or show a block screen. Muted **does not** read page contents, form fields, passwords, or any other on-screen data. |

## Data deletion

All data is stored on your device. Uninstalling Muted erases every byte
Muted has ever stored. There is nothing to delete from a server because
nothing is sent to a server.

## Children's privacy

Muted does not knowingly collect data from anyone, including children
under 13.

## Changes to this policy

If this policy ever changes, the "Last updated" date at the top will
reflect the change, and the new version will be linked from the same
public URL.

## Contact

Questions or concerns? Email **sdwijk91@gmail.com**.
