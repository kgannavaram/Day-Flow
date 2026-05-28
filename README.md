# DayFlow — Smart Daily Planner

A personal daily/weekly task scheduler — installable as a PWA, works offline, with AI planning assistant, WhatsApp sharing, reminders, and print support.

**Live demo:** `https://YOUR-USERNAME.github.io/Day-Flow/`

---

## Features

| Feature | Details |
|---|---|
| Daily view | Time-blocked tasks, drag to reorder, mark done |
| Weekly view | 7-day at-a-glance with progress per day |
| AI Planning | Built-in assistant to optimize or reschedule your day |
| Reminders | Browser push notifications per task |
| WhatsApp | One-tap share your day as a formatted message |
| Print | Clean print layout for paper planning |
| Offline | Works without internet after first load |
| Installable | Add to home screen on iPhone, Android, or desktop |
| No login | All data stored locally on your device |

---

## Deploy to GitHub Pages (5 minutes)

### Step 1 — Create a GitHub account
Go to [github.com](https://github.com) and sign up for free.

### Step 2 — Create a new repository
1. Click the **+** button → **New repository**
2. Name it `scheduler` (or anything you like)
3. Set it to **Public**
4. Click **Create repository**

### Step 3 — Upload the files
1. In your new repo, click **Add file** → **Upload files**
2. Upload all 4 files:
   - `index.html`
   - `sw.js`
   - `manifest.json`
   - `README.md`
3. Click **Commit changes**

### Step 4 — Enable GitHub Pages
1. Go to your repo → **Settings** tab
2. Scroll to **Pages** (left sidebar)
3. Under **Source**, select: **Deploy from a branch**
4. Branch: `main` / Root `/`
5. Click **Save**

### Step 5 — Access your app
After ~2 minutes, your app is live at:
```
https://YOUR-USERNAME.github.io/Day-Flow/
```

---

## Install as an app (optional but recommended)

### iPhone / iPad
1. Open the URL in Safari
2. Tap the Share button → **Add to Home Screen**
3. DayFlow appears as an app icon

### Android
1. Open in Chrome
2. Tap the menu → **Add to Home Screen** or **Install App**

### Desktop (Chrome/Edge)
1. Open the URL
2. Click the install icon in the address bar
3. Click **Install**

---

## WhatsApp integration

Tapping 💬 opens WhatsApp with your full day pre-formatted. Send it to:
- **Yourself** (use "Saved Messages" or your own number) for a personal daily brief
- **Anyone** (family, team) to share your availability

For full two-way editing via WhatsApp, the WhatsApp Business API is required (paid service). The current free integration covers sending.

---

## Notifications

1. Open the app in your browser
2. Click the 🔔 icon on any task, or double-tap to edit and toggle the reminder
3. Allow notifications when the browser asks
4. You'll receive an alert before that task starts

> **Note:** Notifications require the browser/app to be open (or running in background on mobile). For reliable background notifications, use the installed PWA version.

---

## Data & privacy

All your data is stored **locally on your device** using `localStorage`. Nothing is sent to any server. Your tasks never leave your phone or computer.

---

## Customising defaults

To change the default tasks that appear on new days, edit the `DEFAULTS` array in `index.html` (around line 160). Each entry is:

```js
{
  time: '08:30',       // 24h format
  title: 'Deep work',
  tag: 'work',         // work | health | personal | family | break
  note: 'Focus mode',
  done: false,
  reminder: true,
  reminderMins: 15     // alert this many minutes before
}
```

---

## Tech stack

- Vanilla HTML/CSS/JS — no build tools, no dependencies
- Progressive Web App (PWA) with Service Worker
- Anthropic Claude API for AI planning (uses your browser session)
- WhatsApp `wa.me` deep link for sharing
- Web Notifications API for reminders
- `localStorage` for persistent data storage
