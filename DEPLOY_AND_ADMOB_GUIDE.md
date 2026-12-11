# Nova Striker — Free Hosting, Play Store (.AAB) & AdMob Guide

## Files Included in This Package
- `index.html` — Complete PWA-ready Nova Striker game
- `manifest.json` — Android PWA install manifest
- `sw.js` — Offline caching Service Worker
- `icon-512.png` & `icon-192.png` — Play Store & PWA app icons
- `privacy.html` — Play Store & AdMob compliant Privacy Policy (update your contact email!)
- `capacitor.config.json` — Starter config for Android Studio + Capacitor build

---

## Step 1: Free Hosting on Vercel (2 Minutes — ₹0 Cost)
1. Create a free account on **GitHub** (github.com) and **Vercel** (vercel.com).
2. Create a new GitHub repository named `nova-striker` and upload all files from this folder (`index.html`, `manifest.json`, `sw.js`, `privacy.html`, `icon-192.png`, `icon-512.png`).
3. Log in to **Vercel** → click **Add New Project** → import your `nova-striker` repo → click **Deploy**.
4. Your game is now live at `https://nova-striker.vercel.app` and your Privacy Policy is at `https://nova-striker.vercel.app/privacy.html`.
5. Open the link on Android Chrome → tap **Add to Home Screen** — it installs like a real full-screen app!

---

## Step 2: Convert to Play Store `.AAB` with Capacitor + AdMob
Use this method when you are ready to publish on Google Play Store with **Google AdMob** ads:

```bash
# 1. Create a project folder and move all web files into ./www/
mkdir nova-striker-android && cd nova-striker-android
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/android @capacitor-community/admob

# 2. Copy capacitor.config.json here, and copy index.html, manifest.json, sw.js, icons into ./www/
npx cap add android
npx cap sync android
npx cap open android
```

### Adding Google AdMob
1. Create a free account at **admob.google.com** → Add Android App → create:
   - **Rewarded Ad Unit** (for "+150 Star Coins" or "Free Revive")
   - **Interstitial Ad Unit** (every 2–3 Game Overs)
2. Paste your **AdMob App ID** into `android/app/src/main/AndroidManifest.xml`:
   ```xml
   <meta-data
     android:name="com.google.android.gms.ads.APPLICATION_ID"
     android:value="ca-app-pub-XXXXXXXXXXXXXXXX~YYYYYYYYYY"/>
   ```
3. In Android Studio: **Build → Generate Signed Bundle / APK → Android App Bundle (.aab)**.

---

## Step 3: Google Play Console Checklist
1. Register a Google Play Developer account (**$25 one-time fee**).
2. Upload `icon-512.png` as your App Icon, plus a 1024×500 Feature Graphic and 4+ gameplay screenshots.
3. Paste your live Privacy Policy URL (`https://your-site.vercel.app/privacy.html`).
4. **Personal Account Rule:** Run a **Closed Test** with at least **12 testers opted-in continuously for 14 days**, then apply for Production access.
