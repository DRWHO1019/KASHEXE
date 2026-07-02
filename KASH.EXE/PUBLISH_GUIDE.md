# KASH.EXE — Publishing Guide
## How to put your app on the web (and phone)

---

## What's in your project folder

```
kash-exe/
├── index.html      ← The entire app (HTML + CSS + JS)
├── manifest.json   ← Makes it installable as a mobile app
├── sw.js           ← Service worker (offline support)
└── PUBLISH_GUIDE.md
```

> **Note:** You'll need to add `icon-192.png` and `icon-512.png` (square app icons) for the full PWA install experience. Any image tool works — even a free one like [Canva](https://canva.com) or [favicon.io](https://favicon.io).

---

## Option 1 — Netlify Drop (Easiest, Free, 2 minutes)

**Best for:** Getting online fast with zero setup.

1. Go to **[netlify.com/drop](https://app.netlify.com/drop)**
2. Drag your entire `kash-exe/` folder onto the page
3. Netlify gives you a live URL instantly (e.g. `https://kash-abc123.netlify.app`)
4. Optional: click **"Set up a custom domain"** to use your own domain name

✅ Free forever on the starter plan
✅ HTTPS included automatically
✅ No account required to try it

---

## Option 2 — GitHub Pages (Free, Permanent)

**Best for:** Keeping your code versioned and having a stable free URL.

### Step 1 — Create a GitHub account
Go to [github.com](https://github.com) and sign up (free).

### Step 2 — Create a new repository
1. Click the **+** icon → **New repository**
2. Name it `kash-exe` (or anything you like)
3. Set it to **Public**
4. Click **Create repository**

### Step 3 — Upload your files
1. On the repository page, click **"uploading an existing file"**
2. Drag in all files from your `kash-exe/` folder
3. Click **Commit changes**

### Step 4 — Enable GitHub Pages
1. Go to **Settings** → **Pages** (left sidebar)
2. Under **Source**, select **Deploy from a branch**
3. Choose **main** branch → **/ (root)** → click **Save**
4. Wait ~1 minute, then your site is live at:
   `https://YOUR-USERNAME.github.io/kash-exe/`

✅ Free forever
✅ HTTPS included
✅ Easy to update (just upload new files)

---

## Option 3 — Vercel (Free, Fastest CDN)

**Best for:** Best performance globally, auto-deploys from GitHub.

1. Go to [vercel.com](https://vercel.com) and sign up with your GitHub account
2. Click **"Add New Project"** → import your `kash-exe` repository
3. Leave all settings as default → click **Deploy**
4. Done. Your URL: `https://kash-exe.vercel.app`

✅ Free on hobby plan
✅ Automatically redeploys when you push to GitHub
✅ Fastest load times globally (CDN edge network)

---

## Option 4 — Custom Domain (Optional upgrade)

Once your site is live on any platform above, you can point a custom domain (e.g. `kash.yourdomain.com`) to it:

1. Buy a domain from [Namecheap](https://namecheap.com) (~₱600–900/year) or [GoDaddy](https://godaddy.com)
2. In your hosting platform's dashboard, find **"Custom Domain"** or **"Domain settings"**
3. Enter your domain and follow the DNS instructions they give you
4. HTTPS is set up automatically

---

## How to Install on Your Phone (PWA)

Once your app is live at a URL, you can install it on your phone like a native app:

### iPhone / iPad (Safari)
1. Open your site URL in **Safari**
2. Tap the **Share** button (box with arrow)
3. Scroll down → tap **"Add to Home Screen"**
4. Tap **Add** → the app icon appears on your home screen

### Android (Chrome)
1. Open your site URL in **Chrome**
2. Tap the **three dots** menu (top right)
3. Tap **"Add to Home screen"** or **"Install app"**
4. Tap **Add** → it installs like a native app

> The app works **offline** too, thanks to the service worker (`sw.js`). After the first load, KASH.EXE runs without internet.

---

## How to Update Your App Later

When you want to make changes:

1. Edit `index.html` on your computer
2. Go back to your hosting platform and re-upload the file
   - **Netlify Drop:** drag the folder again
   - **GitHub Pages / Vercel:** upload the new file to your repo

Changes go live within seconds to a minute.

---

## Quick Recommendation

| Goal | Best Option |
|---|---|
| Just want it online NOW | **Netlify Drop** |
| Want it permanent + free | **GitHub Pages** |
| Want best performance | **Vercel** |
| Want your own `.com` | Any above + custom domain |

**Recommended path for you:** Netlify Drop first (get it live in 2 min), then connect a GitHub repo later for easier updates.

---

*KASH.EXE v2.1.0 — Built with Claude*
