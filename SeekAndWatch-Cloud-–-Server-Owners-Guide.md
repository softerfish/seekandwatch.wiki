# SeekAndWatch Cloud – Server Owners Guide

This guide covers all settings for server owners in both the **local SeekAndWatch app** and the **SeekAndWatch Cloud web app**.

---

## Table of Contents

1. [Local App: Requests Settings](#local-app-requests-settings)
2. [Local App: APIs & Connections](#local-app-apis--connections)
3. [Web App: Dashboard](#web-app-dashboard)
4. [Web App: Settings](#web-app-settings)
5. [Optional: Instant Sync (Webhook)](#optional-instant-sync-webhook)
6. [Plex Library Sync](#plex-library-sync)
7. [Inviting Friends](#inviting-friends)

---

## Local App: Requests Settings

**Location:** Sidebar → SeekAndWatch Cloud → Requests Settings

### SeekAndWatch Cloud API Key
- **What it is:** A secret key that links your local app to your cloud account.
- **Where to get it:** Cloud Dashboard → Local Server Connection → Generate New Key.
- **Tip:** The key is shown once. Save it somewhere safe.

### Movies Handler
- **Radarr** – Approved movies go directly to Radarr.
- **Overseerr / Jellyseerr** – Approved movies go to Overseerr (which routes to Radarr).

### TV Shows Handler
- **Sonarr** – Approved TV shows go directly to Sonarr.
- **Overseerr / Jellyseerr** – Approved shows go to Overseerr (which routes to Sonarr).

### Enable cloud sync
- **Checked:** The app polls the cloud for approved requests and sends them to your handlers.
- **Unchecked:** The key is saved but no syncing runs.

### Poll interval min / max (seconds)
- How often the app checks for new approved requests.
- **Default:** 75–120 seconds.
- **Minimum:** 30 seconds.
- Leave blank to use defaults.

### Optional: Webhook settings
See [Optional: Instant Sync (Webhook)](#optional-instant-sync-webhook) below.

---

## Local App: APIs & Connections

**Location:** Sidebar → Settings → APIs & Connections

These settings are used when the local app sends approved requests to your services.

### Radarr
| Setting | Description |
|---------|-------------|
| **URL** | Your Radarr instance (e.g. `http://192.168.1.50:7878`). |
| **API Key** | Found in Radarr → Settings → General. |
| **Root Folder** | Where movies are stored. |
| **Quality Profile** | Which profile to use for new movies. |

### Sonarr
| Setting | Description |
|---------|-------------|
| **URL** | Your Sonarr instance (e.g. `http://192.168.1.50:8989`). |
| **API Key** | Found in Sonarr → Settings → General. |
| **Root Folder** | Where TV shows are stored. |
| **Quality Profile** | Which profile to use for new shows. |
| **Language Profile** | (Sonarr v3) Which language profile to use. |

### Overseerr / Jellyseerr
| Setting | Description |
|---------|-------------|
| **URL** | Your Overseerr instance (e.g. `http://192.168.1.50:5055`). |
| **API Key** | Found in Overseerr → Settings → General. |

### Plex
| Setting | Description |
|---------|-------------|
| **URL** | Your Plex server (e.g. `http://192.168.1.50:32400`). |
| **Token** | Your Plex token. Use "Link Plex account" to get it automatically. |

---

## Web App: Dashboard

**Location:** [seekandwatch.com/dashboard.php](https://seekandwatch.com/dashboard.php)

### TMDB Configuration
- **TMDB API Key** – Enables search and poster images. Get a free key from [themoviedb.org](https://www.themoviedb.org/).
- **Test** – Verify your key works.

### Sync my library
- **Last run** – When the library was last synced from Plex.
- **Status** – Idle, Running, or Completed.
- **Auto-sync from Plex** – Set an interval (12h, 24h, 48h, weekly) for automatic syncing.
- **Sync from Plex now** – Manually trigger a sync.

### Local Server Connection
- **Generate New Key** – Creates a new API key for your local app. Invalidates any existing key.
- **Copy** – Copy the key to paste in your local app.

### Invite Friends
- **Create Invite Link** – Generate a one-time link to share with friends.
- **Import from Plex** – If you've linked Plex, import friends from your Plex server to send invites.

### News & Announcements
- Post messages that appear on your friends' dashboards.
- Pin important announcements to keep them at the top.

### Pending Requests
- See a quick count of pending requests.
- Click to go to the full Requests page.

---

## Web App: Settings

**Location:** [seekandwatch.com/settings.php](https://seekandwatch.com/settings.php)

### Account Info
- **First Name** – How you're addressed.
- **Email** – For login and notifications.
- **Current Password** – Required to save changes.

### Change Password
- Set a new password (minimum 8 characters).

### Plex Account
- **Link with Plex** – Connect your Plex account for:
  - Signing in with Plex.
  - Syncing your library from the cloud.
  - Importing friends to send invites.
- **Unlink Plex account** – Disconnect your Plex account.

### Notification Preferences
| Notification | Default | Description |
|--------------|---------|-------------|
| Email me when someone requests something | ON | Get notified of new requests. |
| Email me when I request something myself | OFF | Get notified of your own test requests. |
| Email me when my request is filled | ON | (For friends) Notified when request is ready. |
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

## Optional: Instant Sync (Webhook)

By default, the local app **polls** the cloud every 75–120 seconds. If you want approved requests to sync **instantly**, you can set up a webhook.

### How It Works

1. You approve a request on the cloud (web app).
2. The cloud sends a POST request to your local app's webhook URL.
3. Your local app immediately processes the approved request.

### Requirements

- Your local app must be reachable from the internet (or from your browser if same network).
- **Same network (LAN):** Use your local IP (e.g. `http://192.168.1.50:5050`).
- **Different network:** You need a public URL (reverse proxy, tunnel like Cloudflare Tunnel, Tailscale, etc.).

### Setup Steps

#### 1. In the Local App (Requests Settings)

| Setting | Value |
|---------|-------|
| **Local app URL** | The URL where your local app can be reached. E.g. `http://192.168.1.50:5050` (LAN) or `https://seekandwatch.yourdomain.com` (public). |
| **Webhook secret** | A password/secret that the cloud sends with each webhook call. You make this up. |

#### 2. Save Settings

When you save, the local app registers the webhook URL and secret with the cloud.

#### 3. Test It

1. Go to the cloud web app.
2. Make a test request (or use an existing one).
3. Approve the request.
4. The cloud will POST to your webhook URL.
5. Your local app should receive it and process immediately.

### Troubleshooting

| Problem | Solution |
|---------|----------|
| Webhook never fires | Check that the URL is reachable from outside your network (if not same LAN). |
| "Unauthorized" or "Invalid secret" | Make sure the secret in the local app matches exactly. |
| Still using poll | If webhook fails, the app falls back to polling. Check logs. |
| Firewall blocking | Open port 5050 (or your app's port) on your firewall/router. |

### Security Notes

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

---

## Inviting Friends

### Create an Invite Link

1. Go to the cloud Dashboard.
2. Click **Invite Friends** → **Create Invite Link**.
3. Copy the link and share it (email, message, etc.).

### Import from Plex

If you've linked Plex:
1. Click **Import from Plex**.
2. Select friends from your Plex friends list.
3. Send invites directly.

### Managing Invites

- Each link is typically one-time use.
- You can create multiple links.
- Revoke access by removing the friend from your account (if supported).

### What Friends Can Do

See [Friends Guide](https://github.com/softerfish/seekandwatch/wiki/SeekAndWatch-Cloud-–-Friends-Guide) for details on what friends see and can do.