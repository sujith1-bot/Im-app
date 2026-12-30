# I'm — web app (for hosting)

Static site, no build step. Upload this whole folder as-is.

## Host free on GitHub Pages

1. Create a free GitHub account, then a new **public** repository
   (e.g. `im-app`).
2. Upload every file in this folder to the repo root
   (`index.html` must be at the top level).
3. Repo **Settings → Pages → Build and deployment**: source
   **Deploy from a branch**, branch `main`, folder `/ (root)`. Save.
4. After a minute the site is live at
   `https://<your-username>.github.io/im-app/`.
5. In the I'm iPhone app, tap the gear (⚙️) and paste that URL.
   From then on the app loads this hosted version.

Netlify works the same way: drag this folder onto
app.netlify.com/drop and use the URL it gives you.

## How updates flow

Edit the web files → upload/push the changed files to the host →
open I'm on the iPhone → new version shows. No Mac, no Xcode,
no reinstall for content/feature updates.

## Honest limits

- The native shell itself is still signed with a free Apple ID, so
  the **shell expires after 7 days** and needs one Xcode Run to
  refresh. Content updates do not.
- Data (ticks, lists) is stored in the web view's localStorage on
  the phone. Use **More → Data → Export/Import JSON** to move it.
  Clearing website data in iOS Settings would erase it — export
  now and then as a backup.
- The Apple Watch app syncs with the native SwiftUI data, not yet
  with this web data.
- Works offline after first load (service worker + bundled copy
  inside the iPhone app as fallback).
