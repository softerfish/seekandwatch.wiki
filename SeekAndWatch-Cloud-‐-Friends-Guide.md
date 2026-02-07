# SeekAndWatch Cloud - Friends Guide

This guide is for **friends and family** who have been invited to use SeekAndWatch Cloud by a server owner. You don't need to install anything; just use your browser.

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [Browsing & Searching](#browsing--searching)
3. [Requesting Movies & TV Shows](#requesting-movies--tv-shows)
4. [Checking Your Requests](#checking-your-requests)
5. [Settings](#settings)
6. [FAQ](#faq)

---

## Getting Started

### 1. Get an Invite Link

The server owner will send you a unique invite link. It looks something like:

```
https://seekandwatch.com/invite.php?code=abc123
```

### 2. Create Your Account

1. Click the invite link.
2. Enter your email and create a password.
3. Add your first name (so the owner knows who's requesting).
4. Submit.

### 3. Log In

After registering, log in at [seekandwatch.com](https://seekandwatch.com) with your email and password.

### Alternative: Sign in with Plex

If the server owner uses Plex and you have a Plex account:
1. Click **Sign in with Plex**.
2. Authorize the connection.
3. You're logged in!

---

## Browsing & Searching

### Dashboard

After logging in, you'll see the Dashboard with:
- **Search bar** - Find movies and TV shows.
- **Trending** - Popular titles.
- **Your requests** - Quick view of what you've requested.
- **News** - Announcements from the server owner.

### How to Search

1. Type a title in the search bar (e.g. "The Batman" or "Breaking Bad").
2. Press Enter or click Search.
3. Results show posters, titles, and release years.
4. Click a title for more details.

### What You See

| Badge | Meaning |
|-------|---------|
| **Available** | Already on the server. You can watch it now! |
| **Requested** | You (or someone else) already requested this. |
| **Request** | Click to request this title. |

---

## Requesting Movies & TV Shows

### How to Request

1. Search for or browse to a title.
2. Click the **Request** button.
3. You'll see a confirmation: "Requested!"

### What Happens Next

1. Your request is added to the server owner's queue.
2. The owner's local app picks it up and sends it to their download service (Radarr/Sonarr).
3. Once it's downloaded and added to Plex, the status changes to **Available**.

### Request Limits

Some server owners may set limits (e.g. 5 requests per week). If you hit a limit, you'll see a message.

---

## Checking Your Requests

### My Requests / My History

Go to **My History** (or the Requests section on the Dashboard) to see:

| Status | Meaning |
|--------|---------|
| **Pending** | Waiting for the owner to process. |
| **Approved** | The owner approved it; it's being downloaded. |
| **Available** / **Completed** | Ready to watch on Plex! |
| **Denied** | The owner declined the request. |

### Notifications

If you've enabled email notifications, you'll get an email when:
- Your request is filled (ready to watch).
- The owner posts an announcement.

---

## Settings

**Location:** Click your name or the Settings link in the menu.

### Account Info

| Setting | Description |
|---------|-------------|
| **First Name** | How the owner sees you in their requests. |
| **Email** | Used for login and notifications. |
| **Change Password** | Set a new password (minimum 8 characters). |

### Plex Account

- **Link with Plex** - Sign in faster using your Plex account.
- **Unlink Plex** - Remove the Plex connection.

### Notification Preferences

| Notification | Default | Description |
|--------------|---------|-------------|
| Email me when my request is filled | ON | Get notified when a request is ready. |
| Email me when I log in from a new device | ON | Security alert. |
| Password changed | ON | Confirmation email. |
| Email changed | ON | Confirmation email. |
| Passkey added/removed | ON | Security alerts. |
| Reminder if I haven't made a request | OFF | Nudge to use the service. |

### Passkeys (Optional)

If supported, you can add a **passkey** for passwordless login:
1. Go to Settings → Passkeys.
2. Click **Add Passkey**.
3. Follow your browser's prompts (fingerprint, Face ID, or security key).

---

## FAQ

### Can I see what's already on the server?

Yes! If the server owner has synced their library, you'll see **Available** badges on titles they already have.

### Why does it say "Already requested"?

That title is already in the queue (pending, approved, or previously denied). Wait for it to be processed, or ask the owner if there's an issue.

### How long until my request is ready?

It depends on:
- How often the owner checks requests.
- Download speed and availability.
- Typically a few hours to a day.

### Can I cancel a request?

Usually not from your side. Ask the server owner if you need to cancel.

### I can't log in

- Make sure you're using the correct email.
- Try **Forgot Password** to reset.
- If you used Plex login, try **Sign in with Plex**.

### I didn't get an invite link

Ask the server owner to create a new invite link for you. Each link is usually one-time use.

### Is my data safe?

- Your email and name are stored on SeekAndWatch Cloud.
- Your password is hashed (not stored in plain text).
- The cloud does not have access to the server owner's Plex or media files.

---

## Need Help?

Contact the server owner who invited you; they manage the server and can answer questions about their specific setup.

For general issues with SeekAndWatch Cloud, visit [r/SeekAndWatch](https://www.reddit.com/r/SeekAndWatch/).
