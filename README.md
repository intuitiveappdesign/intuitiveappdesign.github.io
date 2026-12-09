# Intuitive App Design — Multi-App Studio Website

Static, zero-dependency website built to scale across multiple Android apps published by **Intuitive App Design** (`intuitiveappdesign@gmail.com`) while meeting all Google Play Store commercial publishing requirements.

## Directory Structure

```
website/
├── index.html                  # Studio home page (Intuitive App Design)
├── styles.css                  # Shared stylesheet with CSS custom-property theming
├── README.md                   # This hosting & expansion guide
└── apps/
    └── meridian/
        ├── index.html          # Meridian app page (data-theme="meridian")
        ├── privacy.html        # Meridian Google Play Privacy Policy
        ├── support.html        # Meridian Support, FAQ, Data Deletion & Refunds
        └── terms.html          # Meridian Terms of Use
```

---

## Fast Free Hosting Options (HTTPS Required by Google Play)

Google Play requires your **Privacy Policy URL** and **Website URL** to be publicly accessible over **HTTPS** with no login wall or PDF download.

### Option 1: GitHub Pages (Free)
1. Create a public GitHub repository (for example, `intuitiveappdesign.github.io` or `studio-site`).
2. Copy the entire contents of this `website/` folder (`index.html`, `styles.css`, and `apps/`) into the root of that repository and push.
3. In GitHub: **Settings -> Pages -> Source: Deploy from a branch (`main`, `/ (root)`)**.
4. Wait ~1 minute for HTTPS to provision.

### Option 2: Cloudflare Pages or Netlify (Free, Drag-and-Drop)
1. Log into [Cloudflare Pages](https://pages.cloudflare.com) or [Netlify](https://app.netlify.com).
2. Drag and drop this `website/` folder to deploy instantly with automatic HTTPS (and connect a custom domain anytime).

---

## Where to Paste URLs in Google Play Console (for Meridian)

Once hosted (replace `<BASE_URL>` with your live HTTPS URL):

1. **Grow -> Store presence -> Store settings**
   - **Developer name:** `Intuitive App Design`
   - **Email address:** `intuitiveappdesign@gmail.com`
   - **Website:** `<BASE_URL>/` *(or `<BASE_URL>/apps/meridian/`)*
2. **Policy and programs -> App content -> Privacy policy**
   - **Privacy Policy URL:** `<BASE_URL>/apps/meridian/privacy.html`
3. **Once Meridian is live on Google Play:**
   - Update the `#google-play-cta` link in `apps/meridian/index.html` with your live `https://play.google.com/store/apps/details?id=...` URL.

---

## Adding a Future App

1. Copy `apps/meridian/` to `apps/<app-slug>/` and update its `index.html`, `privacy.html` (matching that app's exact manifest permissions and offline/sync model), `support.html`, and `terms.html`.
2. *(Optional)* Add an `html[data-theme="<app-slug>"]` accent override block in `styles.css`.
3. Uncomment and fill in the template `<article class="card">` in the root `index.html`, and add the new app to the Developer table and footer.
