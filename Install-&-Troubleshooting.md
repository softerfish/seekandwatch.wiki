# Installation & Update Guide

## Quick Start

### Unraid App Store Users
**⚠️ Important:** If you installed SeekAndWatch through the Unraid App Store, you **must** update via the Unraid App Store only. The one-click updater is disabled for App Store installations to prevent breaking your setup.

> **Note:** SeekAndWatch is not yet approved in the Unraid App Store. Once approved, App Store users will receive updates automatically through Unraid's update system.

### Manual Docker Installation
For manual Docker installations, you can use the one-click updater or update via Docker pull.

---

## Installation

### Standard Docker Installation

```bash
docker run -d \
  --name=seekandwatch \
  -p 5000:5000 \
  -v /path/to/config:/config \
  -e TZ=America/New_York \
  --restart unless-stopped \
  ghcr.io/softerfish/seekandwatch:latest
```

**Replace `/path/to/config`** with your actual config directory (e.g., `/mnt/user/appdata/seekandwatch`).

### What Happens on First Run

The entrypoint script automatically:
1. Creates `/config/app` directory (writable location for updates)
2. Copies all app files from the image into `/config/app`
3. Runs the application from `/config/app`

**You don't need to do anything** - this happens automatically. Your data (database, backups, logs) stays in `/config`, while the app code lives in `/config/app`.

---

## Understanding the File Structure

### Why `/config/app` Instead of `/app`?

Most Docker containers run from `/app` inside the image, but that directory is **read-only**. To enable the one-click updater, SeekAndWatch needs a **writable location** where it can download and extract new releases.

The SeekAndWatch Solution: The entrypoint script copies the app code from the read-only `/app` (inside the image) to `/config/app` (on your mapped volume), which is writable. This allows:
- ✅ One-click updates to work
- ✅ Your data to stay separate from app code
- ✅ Updates to never touch your database or backups

### Inside the Container

```
/config/                    ← Your mapped volume (writable)
├── app/                    ← App code (created automatically, writable for updates)
│   ├── app.py
│   ├── templates/
│   ├── static/
│   └── ...
├── seekandwatch.db         ← Your database
├── backups/                ← Your backups
├── plex_cache.json         ← Plex cache
└── scanner.log             ← Scanner logs
```

**Important:** The `/config/app` folder is created and managed automatically. You don't need to manually create it or move files there.

---

## Updating

### One-Click Updater (Manual Installations Only)

If you installed manually (not via Unraid App Store), you can use the one-click updater:

1. Click the version badge in the header (top right)
2. If an update is available, you'll see a confirmation dialog
3. Click "Update" to download and install the latest release from GitHub

**How it works:**
- Fetches the latest release from GitHub
- Downloads the release archive
- Extracts files to `/config/app`
- Restarts the application

**Restrictions:**
- ❌ **Disabled for Unraid App Store installs** (always shows instruction to update via App Store)
- ✅ **Available for manual Docker installs** with writable `/config/app`

### Manual Update (Docker Pull)

If you prefer to update manually:

```bash
# 1. Pull the new image
docker pull ghcr.io/softerfish/seekandwatch:latest

# 2. Stop and remove the old container
docker stop seekandwatch
docker rm seekandwatch

# 3. Start with the new image (same command as installation)
docker run -d \
  --name=seekandwatch \
  -p 5000:5000 \
  -v /path/to/config:/config \
  -e TZ=America/New_York \
  --restart unless-stopped \
  ghcr.io/softerfish/seekandwatch:latest
```

The entrypoint will automatically handle the `/config/app` setup on first run.

---

## Troubleshooting

### Files in the Wrong Location

If you see duplicate files in your `/config` folder after an update:

**Symptoms:**
- Files like `app.py`, `templates/`, `static/` appear in `/config` root
- App still runs, but you have duplicate files

**What to do:**
1. **Don't panic** — your app is still running from `/config/app`
2. The cleanup script runs automatically on next container restart
3. If files persist, you can manually delete them (they're not being used)

**Safe to delete from `/config` root:**
- `app.py`, `api.py`, `utils.py`, `models.py`, `presets.py`
- `templates/`, `static/`, `images/` folders
- `requirements.txt`, `README.md`, `Dockerfile`, `docker-compose.yml`
- `.gitignore`, `entrypoint.sh`, `icon.png`

**Never delete:**
- `seekandwatch.db` (your database)
- `backups/` folder (your backups)
- `plex_cache.json`, `scanner.log` (your data)
- `secret.key` (your encryption key)

### Missing Templates Error

If you see `TemplateNotFound: login.html` or similar:

**Cause:** The `/config/app/templates/` folder is missing or incomplete.

**Fix:**
1. Stop the container
2. Delete `/config/app` folder (if it exists)
3. Restart the container — the entrypoint will recreate it automatically

### Update Not Working

**For Unraid App Store users:**
- One-click updater is intentionally disabled
- Update via Unraid App Store only

**For manual installs:**
- Check that `/config/app` exists and is writable
- Check container logs: `docker logs seekandwatch`
- Ensure you have internet access (needs to fetch from GitHub)

---

## FAQ

**Q: Do I need to manually create `/config/app`?**  
A: No. The entrypoint script creates it automatically on first run.

**Q: Can I edit files in `/config/app`?**  
A: Yes, but changes will be overwritten on the next update. For customizations, consider contributing to the project or using environment variables.

**Q: Why are there files in both `/config` and `/config/app`?**  
A: This happens if you had an older installation. The cleanup script moves them automatically on next restart. You can safely delete the duplicates from `/config` root.

**Q: Will my data be lost during updates?**  
A: No. Your database, backups, and cache files in `/config` are never touched by updates. Only the app code in `/config/app` is updated.

**Q: Can I use git to update?**  
A: The one-click updater uses GitHub releases, not git. If you want git-based updates, you'd need to map your git repo as a volume, but the release-based updater is recommended for most users.

---

## Need Help?

If you're still having issues:
1. Check the container logs: `docker logs seekandwatch`
2. Verify your volume mapping is correct
3. Ensure `/config` directory has proper permissions
4. Open an issue on GitHub with your error logs
