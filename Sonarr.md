# Sonarr

SeekAndWatch can talk to Sonarr so you can add TV shows from Smart Discovery (or elsewhere in the app) straight into Sonarr. It can also show your Sonarr library on the Media page and use Sonarr (plus the optional scanner) to know what you "own" so those shows don’t clutter recommendations.

---

## What you get

- **Add to Sonarr**  - Request a show from the app; it’s added to Sonarr with your chosen root folder and quality profile, and Sonarr can search for missing episodes.
- **Media page**  - View your Sonarr series (requested, monitored, downloaded), open them in Sonarr, toggle monitored, run search/refresh.
- **Ownership for Smart Discovery**  - If you enable the **Radarr & Sonarr Scanner** in Settings, shows in Sonarr are treated as "owned" and are hidden from Smart Discovery results. Only shows that **have at least one episode file** count as owned; shows in Sonarr with no episodes yet are not considered owned, so you can still see and request them from the app.
- **Quality profiles**  - The app can list your Sonarr quality profiles so you (or the app) can pick one when adding a show. If none is chosen, it uses the first available profile.
- **Search / refresh**  - From the Media page you can trigger Sonarr search and refresh for a series.

---

## What you need

- **Sonarr** installed and reachable (same machine, Docker, or another server).
- **Sonarr URL**  - Base URL, e.g. `http://192.168.1.10:8989`. No trailing slash; don’t include `/api`.
- **Sonarr API key**  - From Sonarr: **Settings → General → Security → API Key**.
- **TMDB API key**  - Required in SeekAndWatch for adding by TMDB ID and for ownership checks. Add it under Settings in the app.
- **Sonarr** must have at least one **root folder** and one **quality profile**; the app uses the first of each if you don’t pick one.

---

## How it works

- **Add show**  - You pick a TV show (e.g. from Smart Discovery). The app looks up the show in Sonarr via TMDB ID (`/api/v3/series/lookup?term=tmdb:{id}`), then sends Sonarr the series payload (root folder, quality profile, monitored, search for missing episodes). Sonarr adds the show and can start searching.
- **Media page**  - The app calls Sonarr’s API (e.g. `/api/v3/series`) to list your series and shows them with links to open in Sonarr, monitored status, and actions (search, refresh, etc.).
- **Ownership**  - The **Radarr & Sonarr Scanner** (Settings) periodically fetches your Sonarr series list. For each show it gets TMDB ID (or looks it up from TVDB if needed) and stores it. When Smart Discovery builds recommendations, it skips any show that’s in that list (or in Plex/aliases).

---

## Setup

1. In **Sonarr**: create at least one root folder and one quality profile (Settings → Media Management / Quality).
2. In **SeekAndWatch**: go to **Settings → Radarr & Sonarr**.
3. Enter **Sonarr URL** (e.g. `http://192.168.1.10:8989`).
4. Enter **Sonarr API Key** (from Sonarr → Settings → General → API Key).
5. Click **Test** or **Save**; the app will check the connection.
6. (Optional) In **Settings → Radarr & Sonarr Scanner**, enable the scanner and set an interval so Sonarr shows are used for "owned" filtering in Smart Discovery.

---

## How to use it

- **From Smart Discovery (or any TV card)**  - Use the "Request" or "Add to Sonarr" action. The show is added to Sonarr; you can open Sonarr to see it and manage quality/search.
- **From the Media page**  - Open **Media**, switch to TV. You’ll see your Sonarr library, open-in-Sonarr links, and options to search/refresh or toggle monitored.
- **Quality profile**  - If the UI lets you pick a profile when adding a show, choose one; otherwise the app uses the first profile returned by Sonarr.

---

## Troubleshooting

**"Sonarr not configured"**  
- Set **Sonarr URL** and **Sonarr API Key** in Settings → Radarr & Sonarr and save. Make sure Sonarr is running and reachable at that URL.

**"Failed to fetch root folders" / "No root folders configured"**  
- In Sonarr go to Settings → Media Management → Root Folders and add at least one root folder. Then try again from the app.

**"No quality profiles configured" / "Failed to fetch quality profiles"**  
- In Sonarr go to Settings → Quality → Quality Profiles and create at least one profile. Reload the app and try adding a show again.

**"Show not found in Sonarr lookup"**  
- Sonarr couldn’t find the show by TMDB ID. Check that Sonarr is up to date and that the TMDB ID is correct. Sometimes Sonarr’s index needs a moment; try again shortly.

**"Already in your library"**  
- The show is already in Sonarr **and** has at least one episode file (or is considered owned via Plex). Shows in Sonarr with no episodes yet are not treated as owned; if you see this for such a show, run a **Force Refresh** on the Radarr & Sonarr Scanner so the app’s cache is updated.

**"Failed to add show" or error from Sonarr**  
- Check Sonarr logs (Settings → System → Logs). Common causes: invalid root folder path, wrong quality profile ID, or Sonarr returned an error (e.g. duplicate, validation). The app shows Sonarr’s message when it can.

**Add show works but I don’t see it on the Media page**  
- Refresh the Media page. If it still doesn’t show, check that the same Sonarr URL and API key are set and that Sonarr is returning the series in its API.

**Smart Discovery still shows shows I have in Sonarr**  
- Enable the **Radarr & Sonarr Scanner** in Settings and run a **Force Refresh**. The app needs to scan Sonarr periodically to mark those shows as owned. For Sonarr, the scanner may use TVDB ID and look up TMDB ID via TMDB’s find API if Sonarr doesn’t expose TMDB ID for every show.

**Connection test fails**  
- Confirm URL (no trailing slash, no `/api`), correct API key, and that the SeekAndWatch server can reach Sonarr (same host or network). If Sonarr is on HTTPS or a different port, fix the URL accordingly.

---

## Quick reference

| What | Where |
|------|--------|
| Sonarr URL & API key | Settings → Radarr & Sonarr |
| Sonarr API key in Sonarr | Settings → General → Security → API Key |
| Root folders | Sonarr → Settings → Media Management → Root Folders |
| Quality profiles | Sonarr → Settings → Quality → Quality Profiles |
| Add show | Smart Discovery / TV card → Request → Sonarr |
| View Sonarr library | Media → TV |
| Use Sonarr for "owned" | Settings → Radarr & Sonarr Scanner → Enable + refresh |