# Shardlands

A 3D third-person open-world action-adventure that runs in the browser.

## Play

Serve the folder and open it in a modern browser (Chrome, Edge, Firefox):

```bash
python3 -m http.server
```

Then visit http://localhost:8000. An internet connection is needed the first time so the browser can fetch Three.js and the fonts.

Opening `index.html` straight from disk also works, but sign-in needs the game served over http(s).

## Accounts and cloud saves (Firebase)

Players can sign in with Google or with email and password from **Account** on the title screen or the pause menu. While signed in, the journey is saved to Firestore as well as to the browser, so it can be continued on another device. Without Firebase settings the game works exactly as before, saving only in the browser.

One-time setup:

1. Create a project at https://console.firebase.google.com.
2. **Authentication > Sign-in method**: enable **Google** and **Email/Password**.
3. **Firestore Database**: create a database (production mode is fine; the rules below lock it down).
4. **Project settings > Your apps**: add a **Web app** and copy its `firebaseConfig` values.
5. In `index.html`, fill in `window.SHARDLANDS_FIREBASE` near the top of the file (`apiKey`, `authDomain`, `projectId`, `appId`). These values are public by design; the security rules are what protect the data.
6. Deploy the security rules, either by pasting `firestore.rules` into **Firestore > Rules** in the console, or with the Firebase CLI:

   ```bash
   npm install -g firebase-tools
   ```

   ```bash
   firebase login
   ```

   ```bash
   firebase deploy --only firestore:rules --project YOUR_PROJECT_ID
   ```

7. **Authentication > Settings > Authorized domains**: `localhost` is allowed by default. Add any domain you host the game on, for example `superdashtime-hash.github.io` for GitHub Pages.

How sync works:

- Each player's save is one document, `saves/{uid}`, holding the same JSON the game keeps in `localStorage`, plus a timestamp.
- Saves are uploaded at most every 20 seconds while playing, and straight away when pausing, returning to the title or leaving the tab.
- On sign-in the newer copy wins. On the title screen a newer cloud journey is loaded into **Continue**. Mid-game the player is asked before anything is replaced. A replaced local journey is kept in `localStorage` under `shardlands-sky-v2-backup`.
- A journey saved in this browser by a different account is never copied into another account automatically.

## Hosting

GitHub Pages: in the repository's **Settings > Pages**, set **Source** to *Deploy from a branch*, branch `main`, folder `/ (root)`. The game is then served at https://superdashtime-hash.github.io/shardlands/ and updates on every push. Add `superdashtime-hash.github.io` under Firebase **Authentication > Settings > Authorized domains** so sign-in works there. Pages on a private repository needs a paid GitHub plan; on a free plan the repository has to be public.

`firebase.json` also configures Firebase Hosting to serve this folder (`firebase deploy --only hosting`).

## Versions

The current release is **Alpha 1.0.1**. Changes are collected on the `dev` branch and listed in `CHANGELOG.md`, then shipped together as the next update (Alpha 2, Alpha 3, …) by merging into `main`, which is what GitHub Pages serves. Each release gets a tag (`alpha-1`, `alpha-2`, …) and a GitHub release with its changelog notes, made under **Releases > Draft a new release**.

See `CLAUDE.md` for how the code is organised.
