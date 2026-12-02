# Zynk Vercel frontend (separate deployment copy)

This folder contains a separate static/PWA copy of the existing Zynk phone interface. It does not include the Python receiver, private TLS key, certificates, Git history, or desktop build files. The original local project is not modified.

## Deploy

1. Create a new, separate GitHub repository, for example `zynk-pwa`.
2. Upload the *contents of this folder* to the repository root (so `index.html` is at the root).
3. Import that repository into Vercel.
4. Use the framework preset **Other**. Leave Build Command and Output Directory empty/default; this is a static site.
5. Deploy. Vercel will provide an HTTPS URL.

## Current state / important limitation

- The existing controller interface and assets are copied as-is.
- The PWA shell is cached by `sw.js` after the first successful online visit.
- This copy understands a future PC QR URL in this format:
  `https://YOUR-VERCEL-HOST/?pc=192.168.1.20&pin=123456`
- Legacy QR URLs are still parsed by the existing code.
- The PC receiver's QR generator has **not** been changed. It still generates its original local HTTPS QR. The new QR format must be wired into the PC app only after the Vercel URL is known.
- A Vercel HTTPS page connecting to the PC's current self-signed `wss://LAN-IP:8000/ws` may still be rejected by browser TLS validation. Local Network Access permission does not itself make a self-signed certificate trusted. Do not assume live pairing works until tested in Android Chrome and iPhone Safari.
- This is a staging frontend, not a completed connection migration. Keep using the existing local version for normal use until the connection test passes.

## Security

Never upload `cert.pem`, `key.pem`, private keys, PIN databases, or desktop receiver files to this repository. The six-digit pairing PIN is currently part of the existing QR pairing design; treat screenshots/QR codes as temporary credentials and do not publish them.
