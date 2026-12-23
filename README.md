# Atlas — Collaborative Trip Planner (Vercel + Firebase)

Atlas runs with **Firebase Google Sign-In, Email/Password (with Email Verification & Forgot Password)**, and **real-time Cloud Firestore group sync** across phones and browsers.

## Folder Structure
- `index.html` — Complete Atlas app (UI, maps, Explore discovery, built-in rule-based Planning Assistant, Budget, Booking Records, Checklist, Members, Messages, Dark/Light theme, Live Sync).
- `firebase-config.js` — Template for your 6 Firebase Web config values (keep your real copy intact when updating `index.html`).
- `firestore.rules` — Security rules to paste into Firebase Console → Firestore Database → Rules.
- `package.json` — Optional helper to start a local server with `npm start`.
- `.gitignore` — Keeps local temp files out of Git.

---

## 1. Set up Firebase (one time)
1. Go to **https://console.firebase.google.com** → open your `atlas` project.
2. **Build → Authentication → Sign-in method** → enable **Google** and **Email/Password**.
3. **Authentication → Settings → Authorized domains** → make sure `localhost` and your live Vercel domains are listed (e.g., `atlas-your-trip-our-responsibility.vercel.app`).
4. **Build → Firestore Database → Rules** → paste the contents of `firestore.rules` and click **Publish**.
5. Click **Project settings → Your apps → `</>` (Web)** and copy your `firebaseConfig` values into **`firebase-config.js`**.
   - Note: In Google Cloud Console → **APIs & Services → Credentials**, keep Website restrictions on your Firebase Web API key (include `http://localhost:5500/*`, your Vercel URLs, and `https://<project-id>.firebaseapp.com/*`).

## 2. Run locally in VS Code
1. Open the `atlas-project` folder in **VS Code**.
2. Run `npm start` (or use the **Live Server** extension) and open `http://localhost:5500`.

## 3. Deploy updates to Vercel
1. Upload updated files (usually just **`index.html`**, keeping your existing `firebase-config.js`) to your GitHub repository via **Add file → Upload files → Commit changes**.
2. Vercel automatically detects the commit and redeploys within ~20 seconds.

## Notes on Features & Security
- **AI / Planning Assistant:** Uses client-side rule-based logic plus live Nominatim/Wikipedia place lookups (not an external LLM).
- **Bookings:** Tracks existing bookings, PNRs, and ticket photos for your group — it does not purchase or reserve directly with vendors.
- **Data Access:** Trip reads filter server-side by `memberUids`; make sure to publish the updated `firestore.rules` in Firebase Console.
