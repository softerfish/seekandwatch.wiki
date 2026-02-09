# SeekAndWatch Cloud - Server Owners Guide

This guide covers all settings for server owners in both the **local SeekAndWatch app** and the **SeekAndWatch Cloud web app**.

---

## Table of Contents

1. [Local App: Requests Settings](#local-app-requests-settings)
2. [Local App: APIs & Connections](#local-app-apis--connections)
3. [Web App: Dashboard](#web-app-dashboard)
4. [Web App: Settings](#web-app-settings)
5. [Instant Sync (Webhook) - Recommended](#instant-sync-webhook---recommended)
6. [Plex Library Sync](#plex-library-sync)
7. [Inviting Friends](#inviting-friends)
8. [FAQ](#faq)

---

## Local App: Requests Settings

**Location:** Sidebar -> SeekAndWatch Cloud -> Requests Settings

### SeekAndWatch Cloud API Key
- **What it is:** A secret key that links your local app to your cloud account.
- **Where to get it:** Cloud Dashboard -> Local Server Connection -> Generate New Key.
- **Tip:** The key is shown once. Save it somewhere safe.

### Movies Handler
- **Radarr** - Approved movies go directly to Radarr.
- **Overseerr / Jellyseerr** - Approved movies go to Overseerr (which routes to Radarr).

### TV Shows Handler
- **Sonarr** - Approved TV shows go directly to Sonarr.
- **Overseerr / Jellyseerr** - Approved shows go to Overseerr (which routes to Sonarr).

### Enable cloud sync
- **Checked:** The app polls the cloud for approved requests and sends them to your handlers.
- **Unchecked:** The key is saved but no syncing runs.

### Poll interval min / max (seconds)
- How often the app checks for new approved requests.
- **Default:** 75-120 seconds.
- **Minimum:** 30 seconds.
- Leave blank to use defaults.

### Instant sync (webhook) - recommended
We recommend setting up the webhook for instant sync and fewer calls to the cloud. See [Instant Sync (Webhook) - Recommended](#instant-sync-webhook---recommended) below.

---

## Local App: APIs & Connections

**Location:** Sidebar -> Settings -> APIs & Connections

These settings are used when the local app sends approved requests to your services.

### Radarr
| Setting | Description |
|---------|-------------|
| **URL** | Your Radarr instance (e.g. `http://192.168.1.50:7878`). |
| **API Key** | Found in Radarr -> Settings -> General. |
| **Root Folder** | Where movies are stored. |
| **Quality Profile** | Which profile to use for new movies. |

### Sonarr
| Setting | Description |
|---------|-------------|
| **URL** | Your Sonarr instance (e.g. `http://192.168.1.50:8989`). |
| **API Key** | Found in Sonarr -> Settings -> General. |
| **Root Folder** | Where TV shows are stored. |
| **Quality Profile** | Which profile to use for new shows. |
| **Language Profile** | (Sonarr v3) Which language profile to use. |

### Overseerr / Jellyseerr
| Setting | Description |
|---------|-------------|
| **URL** | Your Overseerr instance (e.g. `http://192.168.1.50:5055`). |
| **API Key** | Found in Overseerr -> Settings -> General. |

### Plex
| Setting | Description |
|---------|-------------|
| **URL** | Your Plex server (e.g. `http://192.168.1.50:32400`). |
| **Token** | Your Plex token. Use "Link Plex account" to get it automatically. |

---

## Web App: Dashboard

**Location:** [seekandwatch.com/dashboard.php](https://seekandwatch.com/dashboard.php)

### TMDB Configuration
- **TMDB API Key** - Enables search and poster images. Get a free key from [themoviedb.org](https://www.themoviedb.org/).
- **Test** - Verify your key works.

### Sync my library
- **Last run** - When the library was last synced from Plex.
- **Status** - Idle, Running, or Completed.
- **Auto-sync from Plex** - Set an interval (12h, 24h, 48h, weekly) for automatic syncing.
- **Sync from Plex now** - Manually trigger a sync.

### Local Server Connection
- **Generate New Key** - Creates a new API key for your local app. Invalidates any existing key.
- **Copy** - Copy the key to paste in your local app.

### Invite Friends
- **Create Invite Link** - Generate a one-time link to share with friends.
- **Import from Plex** - If you've linked Plex, import friends from your Plex server to send invites.

### News & Announcements (global announcements)
- Post a short message (e.g. "Server maintenance tonight 8-10pm") that appears once on the dashboard for all users (friends and owners). Cuts down "why isn't it working?" questions. You can delete old announcements from the list.
- In some setups this is under **Admin -> Admin Home -> Global Announcements**.

### Request stats (Admin)
- If you have admin access: **Admin -> Admin Home** shows a **Request stats** card with:
  - **Requests this month** - Count of requests created in the current month.
  - **Most requested titles** - Top titles by request count (with type and count).
  - **Most active requesters** - Who's requesting the most (with request count).
- Helps you see what's popular and who's most engaged.

### Pending Requests
- See a quick count of pending requests.
- Click to go to the full Requests page.

---

## Web App: Settings

**Location:** [seekandwatch.com/settings.php](https://seekandwatch.com/settings.php)

### Account Info
- **First Name** - How you're addressed.
- **Email** - For login and notifications.
- **Current Password** - Required to save changes.

### Change Password
- Set a new password (minimum 8 characters).

### Plex Account
- **Link with Plex** - Connect your Plex account for:
  - Signing in with Plex.
  - Syncing your library from the cloud.
  - Importing friends to send invites.
- **Unlink Plex account** - Disconnect your Plex account.

### Notification Preferences
| Notification | Default | Description |
|--------------|---------|-------------|
| Email me when someone requests something | ON | Get notified of new requests. |
| Email me when I request something myself | OFF | Get notified of your own test requests. |
| Email me when my request is filled | ON | (For friends) Notified when request is ready. |
| **Weekly digest email** | ON | One email per week with a summary (e.g. new requests to approve, requests filled this week, new in library). Turn off in Settings -> Notifications if you prefer not to get it. |
| Email me when I log in from a new device | ON | Security alert for new logins. |
| Password changed | ON | Confirmation when password changes. |
| Email changed | ON | Confirmation when email changes. |
| Passkey added/removed | ON | Security alerts for passkey changes. |
| Copy of invite link when I create one | ON | Email yourself a backup of invite links. |
| Reminder if I haven't set up the API | ON | Nudge to complete setup. |

### Library (Owners)
- Shows how many items are synced (TMDB IDs).
- Note: Sync in progress prevents some actions.

---

## Instant Sync (Webhook) - Recommended

**We recommend using the webhook** for instant sync and to reduce load on the SeekAndWatch Cloud server. With the webhook enabled, the cloud pushes approved requests to your app immediately instead of your app polling every 75-120 seconds. Polling is still used as a **backup** about once every 30-45 minutes in case a webhook delivery fails.

Full configuration guide (including screens and FAQs): [SeekAndWatch Cloud - Server Owners Guide (Wiki)](https://github.com/softerfish/seekandwatch/wiki/SeekAndWatch-Cloud-Server-Owners-Guide).

---

### How it works

1. You (or a friend) approve a request on the cloud (web app).
2. The **cloud** sends a POST request to your local app’s webhook URL (the URL you configure in Requests Settings).
3. Your **local app** receives it and immediately adds the title to Radarr/Sonarr or Overseerr.
4. If the webhook is not reachable, the app still picks up approved requests via **backup polling** every 30-45 minutes (so you don’t need to open ports for poll-only; webhook is optional but recommended).

---

### How to configure

#### 1. In the local app (Requests Settings)

**Add your URL** including the path. The cloud will POST to this URL when a request is approved.

| Setting | Value |
|--------|--------|
| **Local app URL** | The **full URL** to your app’s webhook endpoint, including the path. Example: `http://192.168.2.20:5000/api/seekandwatch/approved`. The **host and port may be different for your install** (e.g. `192.168.1.50:5050` or a public URL like `https://seekandwatch.yourdomain.com/api/seekandwatch/approved`). Use the address where this app is reachable from the cloud. |
| **Webhook secret** | A **random password** you choose (e.g. generate a long random string). The cloud sends it in the `X-Webhook-Secret` header; only requests with this secret are accepted. Use the same value here—do not reuse a password you use elsewhere. |

#### 2. Save settings

When you save, the local app registers the webhook URL and secret with the cloud. Your **poll interval** (min/max seconds) is ignored while the webhook is configured; the app uses a 30-45 minute backup poll instead to reduce server calls.

#### 3. Test it

1. Open the cloud web app and approve a test request.
2. The cloud POSTs to your webhook URL.
3. Your local app should process it within seconds. Check **Last 20 imported** on the Requests Settings page to confirm.

---

### FAQs

**Do I have to be on the same network as the person approving?**  
No. The person approving can be anywhere. The cloud server (on the internet) must be able to reach the URL you configured. If that URL is only on your LAN (e.g. `http://192.168.1.50:5050`), the cloud cannot reach it; use a public URL (tunnel or reverse proxy) for webhooks to work from anywhere.

**Does polling stop when the webhook is enabled?**  
Polling is not disabled; it runs as a **backup** about once every 30-45 minutes. That way, if a webhook delivery fails (e.g. your app was briefly offline), the next poll still picks up approved requests. This also keeps cloud API calls low compared to polling every 75-120 seconds.

**Same network (LAN) vs different network?**  
- **Same network:** Use your local IP (e.g. `http://192.168.1.50:5050`). Only devices (and the cloud, if it could reach it) on that network can hit the URL; in practice the cloud is on the internet, so for the cloud to reach you, you need a public URL or tunnel.  
- **Different network / from anywhere:** Use a public URL: reverse proxy, or a tunnel (e.g. Cloudflare Tunnel, Tailscale, ngrok).

**What if the webhook URL is unreachable?**  
The app falls back to backup polling (every 30-45 min when webhook is configured). Check **Last 20 imported** to see whether items are coming in via `webhook_approved` or `poll_approved`.

---

### Troubleshooting

| Problem | Solution |
|--------|----------|
| Webhook never fires | Ensure the URL is reachable from the internet (use a tunnel or reverse proxy if not on same network). |
| "Unauthorized" or "Invalid secret" | Ensure the webhook secret in the local app matches exactly what the cloud sends. |
| Items only via poll | Webhook delivery may be failing; check firewall, URL, and **Last 20 imported** (source column). |
| Firewall blocking | Open the app’s port (e.g. 5050) or use a tunnel that doesn’t require opening ports. |

---

### Security notes

- The webhook secret is sent in the `X-Webhook-Secret` header. Only requests with the correct secret are processed.
- Use HTTPS for public URLs to protect the secret in transit.
- The webhook endpoint is `/api/seekandwatch/approved`.

---

## Plex Library Sync

Library sync lets the cloud know what you already own so friends see "Available" instead of requesting duplicates.

### How It Works

1. Your Plex library is scanned (via Plex token on the cloud).
2. Each item is matched to a TMDB ID.
3. Only TMDB IDs are stored on the cloud (not titles, posters, or file paths).

### Setup

1. **Link Plex** on the cloud Settings page.
2. On the Dashboard, click **Sync from Plex now** or set an auto-sync interval.

### Auto-Sync Intervals

| Interval | Description |
|----------|-------------|
| Off (manual only) | Only sync when you click the button. |
| Every 12 hours | Good for fast-changing libraries. |
| Every 24 hours | Recommended for most users. |
| Every 48 hours | For slower-changing libraries. |
| Weekly | Minimal syncing. |

### What Gets Synced

- TMDB IDs for movies and TV shows in your Plex library.
- Nothing else (no titles, paths, or actual media).

### Library size limits

Each sync adds up to **10,000 movies** and **10,000 TV shows** at a time. Already-imported titles are skipped so the next run can add more; run sync again (or use auto-sync) until your full library is in.

- **Per-type cap per run:** Up to **10,000** movies and **10,000** TV shows are added per sync. Existing owned items are left in place; only *new* IDs (not already imported) are added, up to 10k of each type. So large libraries sync over multiple runs. Server admins can change this (e.g. in Admin → API Throttle or `system_settings.sync_owned_max_ids_per_type`, 500–50,000).
- **Plex sync run time:** A single Plex sync run is limited to about 30 minutes. Very large libraries may need multiple runs (e.g. hourly cron); items that need TVDB→TMDB resolution are queued and processed over subsequent runs.
- **Request body size (API sync):** If you sync from the local app via the Cloud API, the request body is limited (default 2 MB). Larger payloads get "Request body too large" (413). Admins can raise `sync_owned_max_body_bytes` (about 512 KB–10 MB) if needed.

If your full library is not all synced, run sync again (or rely on auto-sync); already-imported items are skipped and the next run adds more. To allow more than 10k per type per run, ask your server admin to increase `sync_owned_max_ids_per_type`.

---

## Inviting Friends

### Create an Invite Link

1. Go to the cloud Dashboard.
2. Click **Invite Friends** -> **Create Invite Link** (or **Manage Friends** -> **Create invite** in some setups).
3. Copy the link and share it (email, message, etc.). You'll get an email copy of the link if "Copy of invite link when I create one" is on in Settings -> Notifications.

### Import from Plex

If you've linked Plex:
1. Click **Import from Plex**.
2. Select friends from your Plex friends list.
3. Send invites directly.

### Managing Invites

- Each link is typically one-time use.
- You can create multiple links.
- Revoke access by removing the friend from your account (if supported).

### Request notes

Friends can add an optional note when requesting (e.g. "season 2 only" or "prefer 4K"). You see the note when approving the request. Notes are cleared when the request is filled or denied.

### What Friends Can Do

Friends see: **Your requests** carousel (pending + recently filled; filled items drop off after 7 days), **You have X pending request(s)** summary with link to My History, **Recently added** (titles you marked available), request notes when requesting, weekly digest email (default on), and friendly empty states. See [Friends Guide](https://github.com/softerfish/seekandwatch/wiki/SeekAndWatch-Cloud-Friends-Guide) for full details.

---

## FAQ

### Where do I see request stats?

**Admin -> Admin Home.** The "Request stats" card shows requests this month, most requested titles (with type and count), and most active requesters. Helps you see what's popular and who's most engaged.

### What is the weekly digest?

One email per week with a short summary: e.g. new requests to approve, requests filled this week, and new in library. Default is on for owners and friends. Turn it off in Settings -> Notifications if you don't want it. The cloud must run a weekly cron job to send it; if you self-host the cloud, see the cloud docs for cron_digest setup.

### What are request notes?

When a friend requests a title they can add an optional note (e.g. "season 2 only"). You see it when approving. Notes are cleared when the request is filled or denied.

### How do I post a message to all users?

Use **News & Announcements** on the Dashboard (or **Admin -> Admin Home -> Global Announcements** in some setups). Type your message (e.g. "Server maintenance tonight 8-10pm") and post. It appears once on the dashboard for all users.