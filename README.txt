SEBESSA GALAXY WEBSITE + INSTALLABLE PWA

1. Create a PUBLIC GitHub repository, e.g. love-galaxy.
2. Upload ALL five files from this ZIP to the repository ROOT (not the ZIP itself).
3. Go to Settings > Pages > Build and deployment > Deploy from a branch.
4. Select main and /(root), then Save.
5. Open https://YOUR-USERNAME.github.io/love-galaxy/ on a phone.
6. Android Chrome: menu > Install app or Add to Home screen. iPhone Safari: Share > Add to Home Screen (availability varies).

UPDATES:
- Edit index.html with your new features.
- Increase the VERSION in sw.js (v1 -> v2 -> v3...) for every published update.
- Upload BOTH changed files to GitHub. Wait for Pages deployment.
- Installed users receive an update prompt when the new service worker is detected. They may need to reopen the app or connect to the internet.

IMPORTANT: This is an installable website (PWA), not an Android APK. It currently loads Three.js from cdnjs and a font from Google, so full offline operation is NOT guaranteed. Hosting must use HTTPS (GitHub Pages does).

Visual in this file was generated with Microsoft Copilot.
