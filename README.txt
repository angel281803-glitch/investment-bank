Investment Bank Dashboard App

What this is:
- A static, installable web app package made from your HTML file.
- It runs locally/offline after first load when served as a website.
- It does not connect to real banking, logins, payments, or transfers.

Files:
- index.html: the dashboard
- manifest.webmanifest: makes it installable as an app
- service-worker.js: caches it for offline use
- icons/: app icons

Use it locally:
1. Unzip this folder.
2. Double-click index.html to view it in a browser.

Make it feel like an app on your phone:
1. Upload the unzipped folder to a static host like Netlify Drop, GitHub Pages, or Vercel.
2. Open the hosted link on your phone.
3. iPhone Safari: Share -> Add to Home Screen.
   Android Chrome: menu -> Add to Home screen / Install app.

When opened from the home screen, it should open in standalone mode so it shows just the dashboard, not the normal browser page.
