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

**We recommend using the webhook** for instant sync and to reduce load on the SeekAndWatch Cloud server. With the webhook enabled, the cloud pushes approved requests to your app immediately instead of your app polling every 75-120 seconds. When webhook is enabled, polling automatically reduces to once every 60-90 minutes as a backup in case webhook delivery fails.

**Important:** Webhooks require your local app to be publicly accessible from the internet. Local IPs (192.168.x.x, 10.x.x.x, localhost) will NOT work because the cloud server cannot reach them. See setup options below.

---

### How it works

1. You (or a friend) approve a request on the cloud (web app).
2. The **cloud** sends a POST request to your local app's webhook URL.
3. Your **local app** receives it and immediately adds the title to Radarr/Sonarr or Overseerr.
4. If the webhook fails, the app still picks up approved requests via **backup polling** every 60-90 minutes.

---

### Setup Options

You have several options for making your local app reachable by the cloud:

#### Option 1: Direct Public Access (VPS/Cloud Hosting)

If your local app runs on a VPS or cloud server with a public IP:

**Webhook URL:** `https://your-domain.com/api/webhook/approved`

No additional setup needed, just use your domain.

#### Option 2: ngrok (Easiest for Testing)

Perfect for testing or temporary setups:

```bash
# Install ngrok from https://ngrok.com/download
# Run your local app (default port 5000)
ngrok http 5000

# Copy the HTTPS URL (e.g., https://abc123.ngrok.io)
```

**Webhook URL:** `https://abc123.ngrok.io/api/webhook/approved`

**Pros:** Quick setup, HTTPS included  
**Cons:** URL changes each time you restart ngrok (paid plans get persistent URLs)

#### Option 3: Cloudflare Tunnel (Free, Persistent)

Best free option for permanent setups. Creates a secure tunnel from your local machine to Cloudflare's network without opening ports.

##### Quick Start (Temporary Tunnel)

```bash
# Install cloudflared from https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/install-and-setup/installation/

# Run a quick tunnel (URL changes each time)
cloudflared tunnel --url http://localhost:5000

# Copy the HTTPS URL shown (e.g., https://abc-def-123.trycloudflare.com)
```

**Webhook URL:** `https://abc-def-123.trycloudflare.com/api/webhook/approved`

##### Docker / Unraid Setup (Persistent)

For Docker or Unraid users who want a persistent tunnel:

**1. Get a Cloudflare Tunnel token:**
- Go to [Cloudflare Zero Trust Dashboard](https://one.dash.cloudflare.com/)
- Navigate to Networks -> Tunnels
- Click "Create a tunnel"
- Choose "Cloudflared" connector
- Name your tunnel (e.g., "seekandwatch")
- Copy the tunnel token (starts with `eyJ...`)

**2. Add cloudflared container:**

**Docker Compose:**
```yaml
services:
  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared-seekandwatch
    restart: unless-stopped
    command: tunnel --no-autoupdate run --token YOUR_TUNNEL_TOKEN
    network_mode: bridge
```

**Unraid (Community Applications):**
- Search for "cloudflared" in Community Applications
- Or add manually:
  - Repository: `cloudflare/cloudflared:latest`
  - Network Type: Bridge
  - Post Arguments: `tunnel --no-autoupdate run --token YOUR_TUNNEL_TOKEN`

**3. Configure tunnel route in Cloudflare:**
- In the tunnel settings, add a Public Hostname:
  - Subdomain: `seekandwatch` (or whatever you want)
  - Domain: Your Cloudflare domain
  - Service: `http://seekandwatch:5000` (use container name if on same Docker network)
  - Or: `http://192.168.1.50:5000` (use local IP if not on same network)

**4. Use your tunnel URL:**

**Webhook URL:** `https://seekandwatch.yourdomain.com/api/webhook/approved`

##### Standalone Installation (Linux/Windows/Mac)

For running cloudflared as a system service:

**1. Install cloudflared:**
```bash
# Linux (Debian/Ubuntu)
wget https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
sudo dpkg -i cloudflared-linux-amd64.deb

# macOS
brew install cloudflare/cloudflare/cloudflared

# Windows
# Download from https://github.com/cloudflare/cloudflared/releases
```

**2. Authenticate:**
```bash
cloudflared tunnel login
```

**3. Create a tunnel:**
```bash
cloudflared tunnel create seekandwatch
```

**4. Create config file** (`~/.cloudflared/config.yml`):
```yaml
tunnel: YOUR_TUNNEL_ID
credentials-file: /home/user/.cloudflared/YOUR_TUNNEL_ID.json

ingress:
  - hostname: seekandwatch.yourdomain.com
    service: http://localhost:5000
  - service: http_status:404
```

**5. Route DNS:**
```bash
cloudflared tunnel route dns seekandwatch seekandwatch.yourdomain.com
```

**6. Run as service:**
```bash
# Linux
sudo cloudflared service install
sudo systemctl start cloudflared
sudo systemctl enable cloudflared

# Windows (run as Administrator)
cloudflared service install
sc start cloudflared
```

**Webhook URL:** `https://seekandwatch.yourdomain.com/api/webhook/approved`

**Pros:** Free, HTTPS included, persistent URL, no port forwarding needed  
**Cons:** Requires Cloudflare account and domain (free tier works)

#### Option 4: Tailscale Funnel

If you use Tailscale for networking:

```bash
# Enable funnel on your tailnet
tailscale funnel 5000
```

**Webhook URL:** `https://your-machine.your-tailnet.ts.net/api/webhook/approved`

**Pros:** Secure, integrates with existing Tailscale setup  
**Cons:** Requires Tailscale account

#### Option 5: Port Forwarding + Reverse Proxy

For advanced users with their own domain:

1. Forward port 443 on your router to your local machine
2. Set up reverse proxy (nginx, Caddy) with SSL certificate
3. Point your domain to your public IP

**Webhook URL:** `https://seekandwatch.yourdomain.com/api/webhook/approved`

**Pros:** Full control, professional setup  
**Cons:** Requires domain, SSL certificate, router configuration

---

### Configuration Steps

#### 1. In the local app (Requests Settings)

| Setting | Value |
|--------|--------|
| **Webhook URL** | The **publicly accessible** URL where your app receives webhooks. Must be reachable from the internet (not a local IP like 192.168.x.x). See setup options above. |
| **Webhook Secret** | A random password (e.g., `openssl rand -hex 32`). The cloud sends this in the `X-Webhook-Secret` header. Keep it private. |

**Examples:**
- Direct (VPS/cloud): `https://seekandwatch.yourdomain.com/api/webhook/approved`
- ngrok: `https://abc123.ngrok.io/api/webhook/approved`
- Cloudflare: `https://your-tunnel.trycloudflare.com/api/webhook/approved`

**Important:** Do NOT use local IPs like `http://192.168.1.50:5000` or `http://localhost:5000`. The cloud server cannot reach these addresses. Use one of the setup options above to make your app publicly accessible.

#### 2. Test the webhook

Click **Test webhook** button in Requests Settings. This sends a test payload from the cloud to your webhook URL.

**Success:** Shows "Webhook delivered successfully (XXms)"  
**Failure:** Shows error message with details

#### 3. Save settings

When you save, the webhook is registered with the cloud. Poll interval automatically adjusts to 60-90 minutes as backup.

---

### Troubleshooting

| Problem | Solution |
|--------|----------|
| **Webhook failed (connection failed or timeout)** | Your local app is not publicly accessible. The cloud server cannot reach local IPs (192.168.x.x, localhost). Use ngrok, Cloudflare Tunnel, or port forwarding. |
| **Invalid webhook secret** | Secret in local app doesn't match what cloud expects. Re-save settings in local app. |
| **Test succeeds but real webhooks fail** | Firewall may be blocking non-test traffic. Check firewall rules. |
| **Items only via poll** | Webhook delivery is failing. Check webhook logs on cloud (if available). |

---

### Webhook Delivery Logs

The cloud tracks all webhook delivery attempts. Check logs to debug issues:

**Cloud API:** `/api/webhook_logs.php` (requires API key)

Shows:
- Success/failure status
- HTTP status codes
- Response times
- Timestamps

---

### Retry Logic

If webhook delivery fails, the cloud automatically retries:

- **Attempt 1:** Immediate
- **Attempt 2:** After 5 minutes
- **Attempt 3:** After 15 minutes
- **Attempt 4:** After 45 minutes

After 4 failed attempts, the request waits for backup polling (60-90 min).

---

### Security Notes

- Webhook secret is sent in `X-Webhook-Secret` header
- Use HTTPS for public URLs to protect secret in transit
- Discord relay doesn't expose your local network
- Webhook endpoint is `/api/webhook/approved`
- Only requests with correct secret are processed

---

### Performance Impact

**Without webhook (poll only):**
- Local app polls every 75-120 seconds
- Higher API load on cloud
- Delay of up to 2 minutes before processing

**With webhook:**
- Instant processing (< 1 second)
- Poll reduces to 60-90 minutes (backup only)
- 80-90% reduction in API calls

**With Discord relay:**
- Processing within 30-60 seconds
- No direct connection needed
- Minimal API load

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