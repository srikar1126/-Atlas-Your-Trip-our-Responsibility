# Atlas — Complete VS Code Project (Live Mode Only)

**Demo Mode has been completely removed.** Atlas runs with real Firebase SMS OTP and real-time Firestore group sync across phones.

## Folder Structure
- `index.html` — Complete Atlas app (UI, maps, Explore discovery, AI planner, Budget, Bookings, Checklist, Members, Messages, Live Sync).
- `firebase-config.js` — Paste your 6 Firebase Web config values here.
- `firestore.rules` — Security rules to paste into Firebase Console → Firestore → Rules.
- `package.json` — Optional helper to start a local server with `npm start`.
- `.gitignore` — Keeps local temp files out of Git.

---

## 1. Set up Firebase (one time)
1. Go to **https://console.firebase.google.com** → **Add project** → name it `atlas`.
2. **Build → Authentication → Get started → Sign-in method → Phone → Enable → Save**.
   - Tip: Add your and your friends' phone numbers under **Phone numbers for testing** for free OTP verification while testing.
3. **Authentication → Settings → Authorized domains** → make sure `localhost` is listed (it is by default!). Later, add your live domain (`<your-username>.github.io`).
4. **Build → Firestore Database → Create database → Start in test mode → Enable**.
5. Open **Firestore → Rules**, paste the contents of `firestore.rules`, and click **Publish**.
6. Click the **gear icon → Project settings → Your apps → `</>` (Web)**, register `atlas-web`, and copy your 6 `firebaseConfig` values into **`firebase-config.js`**.

## 2. Run on `localhost` in VS Code
1. Open this unzipped `atlas-project` folder in **VS Code**.
2. Option A (easiest): Install the **Live Server** extension, right-click `index.html`, and click **Open with Live Server**.
3. Option B (terminal): Run `npm start` in the VS Code terminal and open `http://localhost:5500`.

You should see a green **`Live`** badge next to **Atlas** in the top bar!

## 3. Push to GitHub & Deploy
```bash
git init
git add .
git commit -m "Atlas live release"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```
Then open your GitHub repo → **Settings → Pages → Branch: `main` → Save** to get your live HTTPS link:
`https://<your-username>.github.io/<your-repo>/`

*(Remember to add `<your-username>.github.io` under Firebase **Authentication → Settings → Authorized domains**!)*

## Production Security Reminder
Before opening the app publicly to strangers, tighten `firestore.rules` per trip member and move returning-user password verification to Firebase Auth / a Cloud Function.
