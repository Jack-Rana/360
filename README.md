<p align="center">
  <img src="./icons/icon-192.png" alt="Contractual Employee Status Tracker Icon" width="96" height="96">
</p>

# Contractual Employee Status Tracker

Installable Progressive Web App (PWA) for tracking contractual employee completion status, contractor-wise progress, and offline-safe local storage.

## Features
- **Completion & Base Percentage**: Live overall percentage, active base percentage (excluding Inactive), progress bar, and contractor-wise breakdown.
- **Move Marked Below**: Automatically keeps pending employees at the top and moves `Done` / `Inactive` rows below with a 1-click **Undo** toast.
- **1-Click Status Updates**: Clean `Pending`, `Done`, and `Inactive` controls with search and contractor filters.
- **Local Persistence**: Automatically saves status updates in browser `localStorage` without clearing data on reload or filter reset.
- **Offline Ready & Exports**: Installable via GitHub Pages (PWA) with Excel and PDF exports.

## Deploy on GitHub Pages
1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, pick `main` and `/ (root)`, then click **Save**.
4. Open your published `https://<username>.github.io/<repo>/` URL and click **Install App** (or use your browser's **Add to Home Screen / Install** menu).
