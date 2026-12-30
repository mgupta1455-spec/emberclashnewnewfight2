# EMBERCLASH: Tournament of Realms (deploy package)

An original 3D fighting game with **25 fighters** (8 elemental champions, 16 creature champions including beasts, hybrids, robots and insectoids, plus the Hollow King boss) and **25 random finishing moves**. The whole game is in **one file, `index.html`**. The other files make it installable on phones.

## Deploy in 3 steps

1. **GitHub:** create a **new, empty** repository and click **"uploading an existing file"**. Open the unzipped folder, select **all 13 files** (Ctrl+A) and drag them in. Click **Commit changes**.
   - Check: the repository's front page must show `index.html` straight away, not a folder.
2. **Vercel:** go to vercel.com/new, **Import** that repository and click **Deploy**. Leave Framework = Other and Root Directory = `./`.
3. Open the `.vercel.app` link.

**Updating an existing site:** upload all 13 files into the same repository so they replace the old ones, then commit. Vercel redeploys automatically.

## Install on a phone
- **Android:** open the link in Chrome, then tap **INSTALL APP** in the menu, or tap ⋮ → **Install app**.
- **iPhone:** open the link in Safari, then tap **Share → Add to Home Screen**.

## If Vercel shows "404 NOT_FOUND"
Vercel didn't find `index.html` at the top of the repository. The usual causes:
- the files are inside a folder in the repository: move them to the top, or set Vercel → Settings → **Root Directory** to that folder's name;
- the `.zip` file was uploaded instead of the files inside it;
- the Vercel project is connected to a different repository.

After fixing it, click **Redeploy** in Vercel.

MIT licence. Three.js is © three.js authors (MIT, `THREE-LICENSE.txt`).
