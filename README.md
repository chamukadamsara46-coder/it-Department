# Accolade Ventures – Sri Lanka Expo 2027 · Digital Invitation

Animated mobile e-invitation (tap-the-seal opening, live countdown, scratch-to-reveal dates, group companies, exhibition gallery, 4-day timeline, calendar save, venue + directions, WhatsApp reply, share button, music).

- **Event:** 14–17 January 2027 · BMICH, Colombo · Booths H1–H5
- `index.html` is the whole invitation; `assets/` holds the logos and banners.

## Before you send it
1. Open `index.html`, find `const WA=""` near the bottom and put your WhatsApp number with country code, digits only (e.g. `"94771234567"`). Guest replies then arrive in that WhatsApp chat.
2. Replace `YOUR-LINK` in the `og:image` line near the top with your live address, so WhatsApp shows a preview picture.
3. Music: `assets/music.mp3` (Netuno Soundtracks, "Empower the Future") plays after the guest taps the seal. Please keep to the licence terms of that track.

## Publish free (GitHub Pages)
1. Create a repository on GitHub and upload everything in this folder (keep `assets`).
2. Settings → Pages → Branch: main / root → Save.
3. Your link: `https://<your-username>.github.io/<repo-name>/` — share this in WhatsApp.

(Netlify Drop, Cloudflare Pages or any web host also works: just upload the folder.)

## Edit
- Companies: the `CO` list in the script (names and `assets/logo-*.png` / `banner-*.jpg` files).
- Replace any image by overwriting the file in `assets/` with the same name.
