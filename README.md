# Home Loan Tracker

A browser-based floating-rate home loan estimator. No build tools or dependencies are required.

## Publish on GitHub Pages

1. Extract the ZIP. Upload the files *inside* this folder to the root of your repository. The `index.html` file must be at the root (not inside another folder).
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the branch containing the files (usually `main`) and `/ (root)`, then **Save**.
4. Wait for Pages to publish. Open the URL shown in the Pages settings. For a project repository it usually looks like `https://USERNAME.github.io/REPOSITORY/`.

On a public Pages site, all published source files can be read by anyone. The app starts with example values; avoid putting your real loan information into the source files or committing a personal backup to a public repository. GitHub Pages availability for private repositories depends on the GitHub plan. A private repository does not necessarily make its Pages site private.

## Install on iPhone

Open the published HTTPS URL in Safari. Tap Share → Add to Home Screen, enable **Open as Web App** if shown, and tap Add. Open it once while online and allow the app files time to cache before testing offline. No App Store installation is needed.

## Your data

Changes are stored in the browser or installed web app on that device. They do not automatically sync between browsers, devices, the original ChatGPT-hosted version and GitHub Pages, or necessarily between Safari and a Home Screen app. To move your data, use Export backup in the old app, save the JSON file privately, then Import backup in the new app. Keep backups somewhere safe: clearing website data, deleting the app, or storage eviction can remove saved entries.

Rate changes are entered manually. The schedule assumes monthly interest, payment at the end of each month and part-payments immediately after that month's EMI. It assumes scheduled payments through the current month have been made. Daily interest, actual payment dates, pre-EMI, fees, taxes and lender rounding can differ from this estimate. The source contains sample loan details; update them in the app with your actual figures.

## Updating the app

Upload revised files to your repository and change the cache version in `sw.js` (for example `home-loan-app-v2`) when you change app files, so the offline cache refreshes. Reopen the app while online to receive the update.
