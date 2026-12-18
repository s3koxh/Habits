# Habits (installable web app)

A habit tracker that installs on your phone like an app. Your data is stored on your phone only.

## Put it on GitHub Pages

1. Sign in at github.com and tap **+** > **New repository**. Name it `habits`, set it to **Public**, and create it.
2. Unzip this folder on your phone (My Files > tap the zip > Extract).
3. In your new repository tap **Add file** > **Upload files** and choose ALL the files from the unzipped folder: `index.html`, `manifest.webmanifest`, `sw.js`, `README.md` and the four `icon-*.png` files. Keep them all in the main folder (no sub-folders). Tap **Commit changes**.
4. Open **Settings** > **Pages**. Under "Build and deployment" choose **Deploy from a branch**, pick branch **main** and folder **/ (root)**, then **Save**.
5. Wait a minute or two. Your app address will be `https://YOUR-USERNAME.github.io/habits/`.

## Install on your Samsung

- **Chrome:** open the address, tap the three dots, then **Add to Home screen** (or **Install app**).
- **Samsung Internet:** tap the menu, then **Add page to** > **Home screen**.

Open it from the new icon. It runs full screen and works offline.

## Good to know

- Habits live in that browser or app on that phone only. They do not sync, and clearing the browser's site data erases them.
- Reminders show only while the app is open or still running in the background. A closed app cannot be woken without a push server.
- To update later, edit the files on GitHub and change `CACHE = "habits-v1"` in `sw.js` to `habits-v2` so phones pick up the new version.
