# Sarfaraaz Sarco

Stock and dealer order app for Sarfaraaz Khan (E32114). It runs fully in the browser with no server, no login and no email, and works offline once opened.

## Files
- `index.html`: the whole app (stock, basket, dealers, order sheets, Excel log)
- `manifest.json`, `sw.js`, `icon-*.png`: make it installable as an app and work offline

## Put it on GitHub Pages
1. Sign in at github.com, then click **+** and choose **New repository**.
2. Name it `sarfaraaz-sarco`, choose **Public**, and click **Create repository**.
3. Click **uploading an existing file**, drag in all 7 files from this folder, and click **Commit changes**.
4. Go to **Settings**, then **Pages**. Under *Branch*, choose `main` and `/ (root)`, then click **Save**.
5. Wait 1 to 2 minutes. Your app is at `https://YOUR-USERNAME.github.io/sarfaraaz-sarco/`.

## Install on each device
- **iPhone (Safari):** open the link, tap **Share**, then **Add to Home Screen**.
- **Android (Chrome):** open the link, tap **⋮**, then **Install app** (or **Add to Home screen**).
- **Laptop (Chrome or Edge):** open the link, then click the install icon in the address bar.

## Updating the app later
Upload the new `index.html` (replacing the old one). In `sw.js`, change the version (for example `sarco-v2` to `sarco-v3`) and upload it too, so phones pick up the new version.

## Your data
Orders, dealer codes and offers are saved on each device. Use **Orders → Backup** daily, and **Restore** to move data between devices.
