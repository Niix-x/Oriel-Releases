# Oriel privacy policy

*Last updated: 16 December 2026*

Oriel (also listed as "Oriel Notch" in the Microsoft Store) is a notch for the top of your Windows screen. It is made by Nix Andriamirija. This page explains what Oriel does with your information.

## The short version

Oriel keeps your data on your PC. It has no account and no ads, and it doesn't send your files, music, notifications or anything you type to its maker. It sends one anonymous check-in a day so its maker knows how many people use it and which features they turn on, and, from version 1.2.3, a short crash report after it crashes (see [Usage count](#usage-count) and [Crash reports](#crash-reports)). From version 1.2.3, the GitHub version's uninstaller also counts the uninstall and asks why, which is optional (see [Uninstalling](#uninstalling)).

## What stays on your PC

- **Settings, tasks, water and focus history, the shelf and the dock's layout**: plain-text files in Oriel's data folder (`%APPDATA%\Oriel`, or the app's own data folder when installed from the Microsoft Store).
- **Notifications**: if you allow it, Oriel reads your Windows notifications to show them in the notch. They are shown and kept on your PC only, and are not sent anywhere.
- **Calendar**: if you allow it, Oriel reads your Windows calendars to show your agenda. Events stay on your PC.
- **Calendar links**: stored in Windows Credential Manager.
- **What's playing**: read from Windows' media controls to show in the notch.

## What goes online, and why

Oriel connects to the internet only for these features:

| Feature | Sent to | What is sent |
|---|---|---|
| Lyrics | LRCLIB (lrclib.net) and lrcmux.dev | The title, artist and length of the song playing |
| Weather | wttr.in | Your approximate location (from your IP address, or the place you set) |
| Public holidays | Nager.Date (date.nager.at) | Your country |
| Calendar links | The address you add | A normal request for that calendar |
| Updates (GitHub version only) | GitHub (api.github.com) | A request for the latest version |
| Usage count (1.2.1 and later) | Oriel's own counter, on Cloudflare (workers.dev) | A random install ID, Oriel's version, GitHub or Microsoft Store, Windows 10 or 11, and (from 1.2.3) which features are switched on |
| Crash reports (1.2.3 and later) | Oriel's own counter, on Cloudflare (workers.dev) | Oriel's version, where in Oriel's code it crashed, and the error |
| Uninstall count (GitHub version, 1.2.3 and later) | Oriel's own counter, on Cloudflare (workers.dev) | The random install ID and Oriel's version |
| Uninstall question (GitHub version, 1.2.3 and later), only if you click Send | Oriel's own counter, on Cloudflare (workers.dev) | The reasons you picked and Oriel's version |

These services have their own privacy policies. Oriel sends them nothing else.

Searching the web from the Launchpad opens Google in your default browser: that search goes through your browser, not through Oriel.

## Usage count

Once a day, Oriel sends a check-in so that its maker can count how many people use Oriel each day and month, which versions they run, and which features are used. It contains:

- a random ID made the first time Oriel runs (not linked to you, your PC, or any account),
- Oriel's version,
- whether it came from GitHub or the Microsoft Store,
- Windows 10 or Windows 11,
- from version 1.2.3, which features are switched on, as on/off values and numbers: the theme, the mascot (off, eyes or duck), minimal notch, the dock and how it shows, the Launchpad button in the dock, sounds, water reminders, reduce motion, Notifications only in Oriel, whether a calendar was added, and whether Oriel starts with Windows. Never what's in them: no calendar names, apps, songs or notifications.

The counter keeps those things, the day (UTC), and the country the check-in comes from (from 16 December 2026). Like any web request, the check-in reaches Cloudflare from your IP address. Cloudflare works out the country from it, and the counter keeps only the country's two-letter code, never the address itself, your city, or the time of day. Check-ins are deleted after 400 days.

Both the GitHub and the Microsoft Store versions send it; there is no setting to turn it off. Only installed copies send it (not copies run from another folder). To get a new ID, delete the `uid=` line from `settings.txt` in Oriel's data folder.

## Crash reports

If Oriel 1.2.3 or later crashes, it writes a short note in its data folder (`crash.txt`) and sends it the next time it starts, then deletes it. The report contains:

- Oriel's version, GitHub or Microsoft Store, and Windows 10 or 11,
- where in Oriel's code it stopped (a file and line of Oriel's source, or a program file name and position),
- the error message, with file paths and anything in quotes taken out first, so names of your files, songs or apps aren't sent.

Crash reports carry no ID, so they can't be linked to your check-ins or to each other. The counter also keeps the country they come from, never the IP address. They are deleted after 90 days. Only installed copies send them.

## Uninstalling

When you uninstall the GitHub version of Oriel 1.2.3 or later, the uninstaller sends the same random ID as the daily check-in and Oriel's version, once. It lets Oriel's maker count uninstalls and see how long Oriel was used before.

Its last page then asks what made you leave. Answering is optional: nothing is sent unless you pick a reason and click **Send**. An answer contains only the reasons you picked and Oriel's version. It carries no ID, so it can't be linked to your check-ins.

The counter keeps these with the day (UTC), and deletes them after 400 days. It doesn't keep your IP address or country with them. The Microsoft Store version sends nothing when it's uninstalled.

## Children

Oriel is not aimed at children and collects no personal information from anyone.

## Removing your data

Uninstall Oriel from **Settings > Apps > Installed apps**. The GitHub version's uninstaller offers to delete your data, and the Microsoft Store version's data is removed with the app.

## Contact

Questions about privacy: open a [discussion](https://github.com/Niix-x/Oriel-Releases/discussions) or report privately through the repository's **Security** tab.
