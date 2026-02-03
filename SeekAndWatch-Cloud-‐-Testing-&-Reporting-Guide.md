# SeekAndWatch Cloud - Testing & Reporting Guide

This guide is for testers helping improve SeekAndWatch Cloud. It explains **what to test**, **how to capture errors**, and **how to send feedback** (bugs, UX issues, and feature ideas) to the team.

**Send all feedback to:** **askus@seekandwatch.com**

---

## 1. What to Test

### Sign-up & login
- [ ] **Register** with email/password — does confirmation email arrive? Does the link work?
- [ ] **Sign in with Plex** — PIN flow, linking, and redirect back to the app.
- [ ] **Passkey sign-in** (if enabled) — register passkey, then sign in with it.
- [ ] **Forgot password** — reset link email and reset flow.
- [ ] **Logout** — session clears and you can’t access protected pages.

### Account & settings
- [ ] **Profile** — change name, email, password; confirm emails/notifications work.
- [ ] **Notification preferences** — turn options on/off, save, then trigger events (e.g. new request, request filled) and check you only get emails for enabled options.
- [ ] **Plex** — link account, sync library; check “Sync from Plex” and that owned count updates; unlink and re-link.
- [ ] **Library** — clear owned library; sync again and confirm items return.

### Dashboard & requests
- [ ] **Search** — search for movies/shows; results load and “Request” works.
- [ ] **Request flow** — submit a request; owner sees it; mark filled/acknowledge; requester gets “request filled” email (if enabled).
- [ ] **Already in library** — as owner, items you own show “Already in library” (or similar) where expected.
- [ ] **TMDB API key** — owner adds key in Settings; search and library sync work.

### Friends & invites (server owner)
- [ ] **Create invite** — generate link/code; confirm “email me a copy” only if that notification is on.
- [ ] **Import from Plex** — invite friends from Plex; they receive invite and can join.
- [ ] **Friends list** — see linked friends; remove if applicable.

### Edge cases & errors
- [ ] **Invalid/expired links** — confirmation, reset, invite links; expect clear messages, not raw errors.
- [ ] **Rate limiting** — many rapid requests; expect a clear “slow down” message.
- [ ] **Long Plex sync** — start sync, leave; check status and that it completes or shows progress.
- [ ] **Different browsers/devices** — quick smoke test on another browser or device.

---

## 2. How to Gather Errors

### Browser developer tools (best for “something broke” reports)

1. **Open DevTools**
   - **Chrome/Edge:** `F12` or `Ctrl+Shift+J` (Windows) / `Cmd+Option+J` (Mac)
   - **Firefox:** `F12` or `Ctrl+Shift+K` / `Cmd+Option+K`
   - **Safari:** Enable Develop menu in Preferences, then `Cmd+Option+C`

2. **Console tab**
   - Look for **red** messages (errors) and **yellow** (warnings).
   - Right‑click in the console → **Save as…** or **Copy** to capture the text.

3. **Network tab**
   - Reproduce the problem (e.g. click “Sync from Plex”, submit request).
   - Find the request that failed (red or status 4xx/5xx).
   - Click it → **Headers** and **Response** (or **Preview**) — copy or screenshot.

### What to capture
- **Exact error text** from the console (copy/paste).
- **URL** of the page when it happened.
- **What you did** right before (e.g. “Clicked Sync from Plex”, “Submitted request for Movie X”).
- **Screenshot** of the error message or broken UI.

---

## 3. How to Email Bug Reports

**To:** **askus@seekandwatch.com**

**Subject (example):** `[SeekAndWatch] Bug: Plex sync stops after 10 minutes`

**In the body, include:**

1. **What you did** (short steps, e.g. “Went to Dashboard → Sync from Plex → clicked Sync”).
2. **What you expected** (e.g. “Library count should go up”).
3. **What actually happened** (e.g. “Count stayed 0, no error on screen”).
4. **Environment (if you know it):**
   - Browser and version (e.g. Chrome 120, Firefox 121).
5. **Errors:** Paste console errors or server log lines, or attach a screenshot.
6. **When it happened:** Date and approximate time (and timezone if relevant).

**Attachments:** Screenshots or a short screen recording are very helpful.

---

## 4. Reporting Annoying Flows & UX Improvements

If something works but feels confusing, slow, or annoying, we want to hear it.

**To:** **askus@seekandwatch.com**

**Subject (example):** `[SeekAndWatch] UX: Hard to find where to sync library`

**Include:**

1. **What you were trying to do** (e.g. “Sync my Plex library”).
2. **What was annoying or confusing** (e.g. “I had to open Settings first; expected a button on the dashboard”).
3. **Idea for a better flow** (e.g. “Put ‘Sync library’ next to the library count on the dashboard”).
4. **Optional:** Short description of your role (e.g. “I’m the server owner and sync once a week”).

No need to attach errors unless something actually broke; a clear description of the flow and your suggestion is enough.

---

## 5. Feature Requests

**To:** **askus@seekandwatch.com**

**Subject (example):** `[SeekAndWatch] Feature: Export my request history as CSV`

**Include:**

1. **What you want** (one short sentence, e.g. “Export my request history as CSV”).
2. **Why it would help** (e.g. “So I can share the list with friends or keep a backup”).
3. **Optional:** How you’d expect it to work (e.g. “A button on My Requests that downloads a CSV”).

We can’t promise every idea will be built, but we do read and consider them.

---

## 6. Quick Reference

| Type of feedback | Subject prefix      | Send to                |
|------------------|---------------------|------------------------|
| Bug / error      | `[SeekAndWatch] Bug:` | askus@seekandwatch.com |
| Annoying flow / UX | `[SeekAndWatch] UX:` | askus@seekandwatch.com |
| Feature idea     | `[SeekAndWatch] Feature:` | askus@seekandwatch.com |

**Always include:** What you did, what happened, and (for bugs) browser/device and any error text or screenshot.

Thank you for helping make SeekAndWatch better.
