# NorthCart — Simple edition

Local grocery and errand ordering for Northgate Gardens Complex. No accounts, server or database. Orders go to +260772848591 on WhatsApp. K5 per list, 20 words per list, cash or mobile money. Daily service hours 07:00–19:00; orders require manual confirmation. Word limits do not measure weight; confirm heavy/bulky orders manually. No payment is collected online.

## GitHub Pages
1. Extract the ZIP. Open your existing GitHub repository (or create one).
2. Upload the **contents** of the extracted folder, including `assets`, at the repository root. Replace old versions of index.html, CSS, JS, manifest and service worker; remove obsolete service worker registrations if your previous site used a different worker path.
3. Go to Settings → Pages → Build and deployment → Deploy from a branch. Select main and /(root), then Save.
4. Open the published Pages URL. Test the form on your phone, including the WhatsApp message. Confirm the correct phone number before sharing.

Local preview: open index.html, or run `python -m http.server 8000` from this folder and visit http://localhost:8000. PWA installation depends on browser support and HTTPS (localhost also works). The cached page can be opened offline after a successful visit; sending orders requires internet. No customer details are stored by this site. The hero image is included as an optional unused asset to keep the ordering screen simple. The logo is the newly supplied artwork, cropped for the header. The site is a replacement build from the available requirements, not an in-place edit of the previous source files.
