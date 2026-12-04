# Oriel privacy policy

*Last updated: 5 December 2026*

Oriel (also listed as "Oriel Notch" in the Microsoft Store) is a notch for the top of your Windows screen. It is made by Nix Andriamirija. This page explains what Oriel does with your information.

## The short version

Oriel keeps your data on your PC. It has no account, no ads and no tracking, and it doesn't send your data to its maker. From version 1.2.1 it sends one anonymous check-in a day so its maker knows how many people use it (see [Usage count](#usage-count)).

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
| Usage count (1.2.1 and later) | Oriel's own counter, on Cloudflare (workers.dev) | A random install ID, Oriel's version, GitHub or Microsoft Store, and Windows 10 or 11 |

These services have their own privacy policies. Oriel sends them nothing else.

Searching the web from the Launchpad opens Google in your default browser: that search goes through your browser, not through Oriel.

## Usage count

Once a day, Oriel 1.2.1 and later send a check-in so that its maker can count how many people use Oriel each day and month, and which versions they run. It contains exactly four things:

- a random ID made the first time Oriel runs (not linked to you, your PC, or any account),
- Oriel's version,
- whether it came from GitHub or the Microsoft Store,
- Windows 10 or Windows 11.

The counter keeps those four things and the day (UTC). Like any web request, the check-in reaches Cloudflare from your IP address, but the counter doesn't store it, nor your location, time of day, or anything about your apps, music, notifications or settings. Check-ins are deleted after 400 days.

Both the GitHub and the Microsoft Store versions send it; there is no setting to turn it off. Only installed copies send it (not copies run from another folder). To get a new ID, delete the `uid=` line from `settings.txt` in Oriel's data folder.

## Children

Oriel is not aimed at children and collects no personal information from anyone.

## Removing your data

Uninstall Oriel from **Settings > Apps > Installed apps**. The GitHub version's uninstaller offers to delete your data, and the Microsoft Store version's data is removed with the app.

## Contact

Questions about privacy: open a [discussion](https://github.com/Niix-x/Oriel-Releases/discussions) or report privately through the repository's **Security** tab.
