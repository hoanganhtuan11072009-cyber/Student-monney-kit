STUDENT MONEY KIT — PWA PACKAGE

WHAT THIS IS
- Installable Progressive Web App (PWA) package.
- Splash screen is embedded in index.html.
- Supports offline shell caching through sw.js.
- Current app data is stored locally in the browser (localStorage).
- No account login or cloud sync is currently configured.
- This is not a signed Android APK and is not published on Google Play.


DEPLOY TO GITHUB PAGES (FREE HTTPS)
1. Sign in to GitHub and create a new repository (e.g. student-money-kit). If you want it public, choose Public.
2. Upload the contents of this package (index.html, manifest.webmanifest, sw.js, icons folder) to the repository root. Do not upload the ZIP as the only file.
3. In the repository, open Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Choose branch main and folder /(root), then Save.
6. Wait for GitHub Pages to publish. The site URL will be shown in Settings > Pages.
7. Open the HTTPS site URL on Android Chrome. Use ⋮ > Install app (or Add to Home screen).


INSTALL ON ANDROID
- Open the deployed HTTPS URL using Chrome.
- Tap the browser ⋮ menu > Install app / Add to Home screen.
- Confirm the install prompt. Launch it from the home-screen icon.
- First visit needs internet. The cached app shell may work offline after it has loaded successfully once.


DATA & PRIVACY
- Income, expenses, budgets, and goals are saved locally in the browser on the device.
- Clearing browser site data or uninstalling/resetting the browser may delete this information.
- The existing Export function produces a text summary; it is not a full restore backup.
- Cloud sync, login, and cross-device restore are not implemented yet.
- Do not enter passwords, bank credentials, card numbers, or other highly sensitive information.


CLOUD SYNC — REQUIRED NEXT SETUP
To add private cross-device synchronization, a cloud project and authentication provider must be configured (for example Firebase Authentication + Firestore), security rules must be deployed, and the app code must be connected to that project's configuration. This cannot be safely completed without the project being created/configured and tested. Do not expose admin/service-account credentials in the client app.


GOOGLE PLAY / APK
- This package is a web PWA, not an Android APK.
- A Google Play release requires an Android wrapper/build (for example Trusted Web Activity), package ID, app signing, Play Console account, store listing, and testing. None are set up here.
