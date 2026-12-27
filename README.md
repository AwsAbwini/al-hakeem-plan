# Al-Hakeem Housing – channel plan

Marketing plan website (Arabic, right to left) for Facebook, OpenSooq and WhatsApp, with a shared idea pool stored in Firebase Firestore.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole site |
| `logo.jpg`, `seal.jpg` | Brand logos |
| `firebase-config.js` | Firebase settings for the idea pool (paste yours here) |
| `firestore.rules` | Security rules to paste into Firebase: who may write |
| `seed-data.json` | The 33 ideas and 23 comments exported from the Claude page, imported once from the site |

## Set up the idea pool (Firebase, free plan)

1. Go to https://console.firebase.google.com and create a project. Google Analytics is not needed.
2. **Build → Firestore Database → Create database.** Choose production mode and a nearby location (for example `eur3` or `europe-west`).
3. **Firestore → Rules:** paste the contents of `firestore.rules`, replace `your.email@gmail.com` with the admin's Google email, and click **Publish**. Anyone signed in with Google can then add ideas and comments and change status or format; only the writer of an item or the admin can edit its text or delete it.
4. **Build → Authentication → Get started → Sign-in method → Google → Enable.**
5. **Authentication → Settings → Authorized domains → Add domain:** `YOUR-USERNAME.github.io` (and your custom domain, if your GitHub Pages uses one).
6. **Project settings (gear) → General → Your apps → Web (`</>`)**: register an app, copy the `firebaseConfig` values into `firebase-config.js`.
7. Open the site, sign in with Google, and click **«استيراد الأفكار والتعليقات من صفحة Claude»** once. The button only shows while the pool is empty.


## Host on GitHub Pages

This repository is a separate project site, so it does not affect your other GitHub Pages site. It is served at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

1. Push this folder to a new GitHub repository.
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save.**
3. After a minute or two the site is live at the address shown on that page.

Note: a GitHub Pages site is public to anyone who has the link.
