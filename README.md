# Italy trip cards - Home Screen app

What's in this folder
- index.html: the trip page (same content as the Claude version, Dec 23)
- manifest.webmanifest, icon-*.png: app name and icon
- sw.js: keeps the page working offline after the first visit

1. Put the folder online
   Upload all six files, unchanged, to any static web host, for example
   Netlify Drop (drag the folder onto the page) or GitHub Pages.
   Note: anyone who has the address can see the itinerary.

2. Add it to your iPhone
   Open the address in Safari, tap Share, then "Add to Home Screen".
   The icon opens the page full-screen, like an app.

3. Updating later
   Replace index.html on the host and change VERSION at the top of sw.js
   (for example to italy-2027-v2), then reopen the app twice.

Ticks are stored inside the app on that phone only.
