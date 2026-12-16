GAME DECK - install as an app (PWA)
====================================

Keep these files together in one folder:
  index.html, sw.js, manifest.webmanifest, icon-192.png, icon-512.png, icon-maskable-512.png

An installable web app has to be served over https (or from localhost).
Opening index.html straight from disk still works as a normal page, but it can't be installed.

Option 1 - host it for free
  Upload the whole folder to any static host (GitHub Pages, Netlify Drop, Cloudflare Pages, ...).
  Open the https address in Chrome or Edge, then use the install icon in the address bar,
  or Customize > Data > "Install as an app" inside the deck.

Option 2 - run it on your own computer
  Open a terminal in this folder and run:   python3 -m http.server 8080
  Then open http://localhost:8080 in Chrome or Edge and install it from the address bar.

Good to know
  - The installed app keeps its own storage, separate from any copy you opened from a file.
    To move your games and profiles over, use Customize > Data > Back up everything, then Restore a backup.
  - Updating: replace index.html with the new version. The app updates itself the next time it opens.
  - Uninstall it like any other app, or from chrome://apps.
