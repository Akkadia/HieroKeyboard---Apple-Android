HieroKeyboard - installable offline app
by Egyptology Lessons (Sami Makhlouf)

WHAT'S IN THIS FOLDER
  index.html             the whole app (all hieroglyph, Hieratic and Demotic signs are built in)
  manifest.webmanifest   tells phones the app's name, colours and icon
  sw.js                  keeps a copy of the app on the phone so it works offline
  icon-*.png             home-screen icons

1. PUT IT ONLINE (free, about 2 minutes - do this once)
   Phones only install apps from a web address (https), not from a file.
   Easiest: Netlify Drop
     - Go to https://app.netlify.com/drop
     - Drag this whole folder onto the page.
     - You get an address like https://something.netlify.app
       (make a free account to keep it and choose a nicer name).
   Or: GitHub Pages, Cloudflare Pages, or your own website - upload all files together.

2. INSTALL ON A PHONE
   iPhone / iPad (must use Safari):
     open the address > tap Share > Add to Home Screen > Add
   Android (Chrome):
     open the address > tap the three-dot menu > Install app (or Add to Home screen)

3. OFFLINE
   Open the installed app once while online (this saves the app and its fonts).
   After that it opens and works with no internet.

NOTES
  - Each phone keeps its own custom keys, uploaded pictures and Copy/Paste memory.
  - To publish an update: replace index.html, and change "v1" to "v2" in the
    first line of sw.js so phones pick up the new version.
