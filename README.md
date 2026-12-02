# Auto Hire Jayaas

A phone app for an auto (PickMe) driver: daily earnings, meter readings, fuel, PickMe commission, other costs, profit split, hire price calculator and full monthly/yearly reports.

It is a Progressive Web App (PWA): you host it free on GitHub Pages, then install it on your phone like a normal app. It works without internet once installed.

## Put it on GitHub Pages

1. Sign in at github.com and create a new **public** repository, for example `auto-hire`.
2. Click **Add file → Upload files**, drag in **all the files in this folder** (including `.nojekyll`), and click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and click **Save**.
4. After a minute or two your app is live at `https://YOUR-USERNAME.github.io/auto-hire/`.

## Install it on your phone

- **Android (Chrome):** open the link, tap **Install app on this phone** in the green header (or ⋮ menu → **Install app** / **Add to Home screen**).
- **iPhone (Safari):** open the link, tap **Share → Add to Home Screen**.

## Where your data is kept

- Everything is saved **on your phone** inside the app (IndexedDB). It stays there for good, with nothing deleted automatically. The app also asks the phone to protect its storage.
- Your data is **not** uploaded to GitHub. The GitHub page only holds the app itself, so nobody else can see your numbers.
- Data can still be lost if you uninstall the app, clear Chrome's site data, reset or lose the phone. So **make a backup regularly**: Full report → Backup → **Share backup** (save it to Google Drive or send it to yourself on WhatsApp). The app reminds you when a backup is more than 7 days old.
- On a new phone: install the app, then Full report → Backup → **Restore from file**.

## Moving your entries from the Claude version

In the Claude app: Full report → scroll down → **Download full backup**. Then in this app: Full report → Backup → **Restore from file** and pick that file.

## Updating the app later

Replace `index.html` (and any other changed files) in the repository. Also change `VERSION` at the top of `sw.js` (for example `auto-hire-v2`) so phones pick up the new version. Your saved data is not affected.
