Tibetan lookup v1.5.3 - installable offline web app (static files). One package for Netlify and Vercel.
Contents: index.html (app + data), sw.js (offline cache), manifest.webmanifest + icons/ (install on phone), _headers (Netlify) and vercel.json (Vercel) so phones always fetch the newest version.
NETLIFY  Drag this ZIP (or the unzipped folder) onto the site's Deploys page (or app.netlify.com/drop for a new site).
VERCEL   Unzip. Either (a) copy all files over the project's repository root and commit, or (b) run "vercel --prod" inside the unzipped folder. No build step: framework "Other", output directory = project root.
PHONE    Open the https address once online. Android Chrome: menu > Install app. iPhone Safari: Share > Add to Home Screen. Phones refresh on the next open after a new deploy.
v1.5.3: data from tibetan-lookup-data-sheet-books-1-2-complete_v4.xlsx (131 cards, 7 fields); author and book as separate hashtags; search in English medium; edge-handle field panel (translucent, movable to the left or right side).
