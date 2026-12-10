# StreamVault

A private cinema you can open in the browser. Watch films, search the library, and manage everything from an admin panel. Playback is stream-only — saving, downloading, and picture-in-picture are turned off.

## What you can do

- Browse the library, filter by category, and search by title
- Watch a film with related titles beside it
- Open **Admin**, set a password the first time, then:
  - see library stats
  - upload a video (up to 100 MB; a poster frame is captured automatically)
  - edit, feature, hide, or delete titles
  - change the site name, hero text, and admin password

Uploads and the admin password stay in this browser (IndexedDB). The four films already in the library — Big Buck Bunny, Sintel, Drift, and Flower Study — play immediately, no setup required.

## Pages

| Path | What it is |
| --- | --- |
| `/` | Public library and hero |
| `/watch/:id` | Player |
| `/admin/login` | Create or enter the admin password |
| `/admin` | Overview |
| `/admin/videos` | Library manager |
| `/admin/upload` | Upload |
| `/admin/settings` | Site copy and password |

## Project website

The static project website lives in `docs/` and is published with GitHub Pages
by the `Deploy project website` workflow. In the repository settings, set
**Pages → Build and deployment → Source** to **GitHub Actions**. The project
website is a landing page; the StreamVault app itself still needs its supported
application deployment and is not hosted by GitHub Pages.
