# SeekAndWatch Cloud

[https://www.seekandwatch.com](https://seekandwatch.com)

SeekAndWatch Cloud is a **hosted web app** that connects your friends and family to your home media server. Friends request movies and TV shows on the cloud site; your **local** SeekAndWatch app fetches those requests so you can approve or deny them. The cloud never talks to your Plex or Radarr/Sonarr. You run everything from home.

---

## How it works

### The mailbox idea

1. **Friends** use the cloud site only. They don't connect to your home. When they click "Request" on a title, the request is stored in the cloud under your account.
2. **Your local SeekAndWatch app** runs on your machine. You give it an **API key** from the cloud. The app **polls** the cloud on a schedule (e.g. every minute) to pick up new requests.
3. **You approve or deny** each request in the local app. Approved items are sent to Radarr, Sonarr, or Overseerr from your machine.
4. **No open ports or VPNs** – Your server always connects out to the cloud. The cloud never connects in to you.

### Who does what

| Who | Where | What |
|-----|--------|------|
| Server owner | Cloud | Create account, generate API key, create invite links, optionally add TMDB key for search, post news. |
| Server owner | Local SeekAndWatch | Paste API key on the **Requests** page; set movie/TV handler (Radarr/Sonarr/Overseerr). |
| Friend | Cloud | Register with your invite link, browse/search, click "Request" on titles. |
| Server owner | Local SeekAndWatch | Open **Requests** in the sidebar to see the queue; approve or deny each request. |
| Local app | Your machine | On approve: send to Radarr/Sonarr/Overseerr and update the request status on the cloud. On deny: mark failed or remove from cloud. |

---

## Setup: get going

### What you need

- **Plex** (or similar) and **Radarr**, **Sonarr**, or **Overseerr** on your home machine.
- **Local SeekAndWatch app** installed and running.
- An account on SeekAndWatch Cloud (e.g. [seekandwatch.com](https://seekandwatch.com)). Some sites require a master invite code to register as an owner; if so, get one from the site operator.

### Server owner: connect the cloud to your app

1. Log in to SeekAndWatch Cloud @ [https://www.seekandwatch.com](https://seekandwatch.com).
2. On the dashboard, go to **Local Server Connection** and click **Generate New Key**.
3. Copy the API key (it is shown once; save it somewhere safe).
4. Open your **local SeekAndWatch app** -> **Beta** → **Cloud Requests**.
5. Paste the API key under, "SeekAndWatch Cloud API Key."
6. Choose how to handle movies and TV (Radarr, Sonarr, or Overseerr) and fill in any required settings.
7. Save. The app will start polling the cloud for requests.

### Server owner: invite friends

1. On the cloud dashboard, go to **Invite Friends** and click **Create Invite Link**.
2. Share the link (e.g. by email or message). Friends open it to register.
3. After they register, they can browse/search (if you added a TMDB key) and click **Request** on titles. Those requests show up in your local app.

### Friends: request something

1. Use the invite link from the server owner to register.
2. Log in to the cloud site.
3. Browse or search for movies and TV shows, then click **Request** on a title. If you see "Already requested," that title is already in the owner's queue.

---

## Where to accept requests

**In your local SeekAndWatch app:**

- Open **Requests** in the sidebar.
- The queue lists all pending requests from the cloud. Each row shows who requested what and when.
- Use **Approve** or **Deny** for each request. Approved items are sent to Radarr, Sonarr, or Overseerr according to the handler you chose on the Requests page.
- The app updates the cloud so friends see statuses (e.g. pending, completed, denied) on their side.

You do **not** accept or manage requests on the cloud website; that is only for creating an account, generating the API key, inviting friends, and (for friends) submitting requests. All approval and handling happens in the local app.

---

## Troubleshooting

- **Requests never show up in the local app**  
  On the **Requests** page, check that the API key is correct and saved. Generate a new key on the cloud if needed (that invalidates the old one). Ensure the local app is running and can reach the internet (no firewall blocking outbound HTTPS).

- **"Invalid key" or cloud returns an error**  
  Regenerate the API key on the cloud dashboard and paste the new key on the **Requests** page in the local app. Save and try again.

- **Friend says "Already requested"**  
  That title is already in your queue (pending, approved, or previously denied). They can wait for you to process it, or you can remove or deny it in the local app so it can be requested again (if your app supports reset).

- **Approved request didn't go to Radarr/Sonarr/Overseerr**  
  In the local app, check **Requests** (or the handler section): correct URL, API key, and root folder or quality profile. Check the app logs (e.g. **Settings → Logs**) for errors.

- **Friend can't register**  
  They must use the exact invite link you created. Each link is usually one-time use. Create a new invite link and share it again.

- **I lost my API key**  
  Generate a new key on the cloud dashboard and paste it on the **Requests** page in the local app. The old key stops working.