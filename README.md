Duo Studio

A browser-based remote photobooth. Two people on different devices join with a 4-digit code, appear side by side on camera, take four photos together, and download a finished photo strip.

Features
Join with a simple 4-digit code, no sign-up
Live side-by-side video; host on the left, guest on the right on both devices
Synchronized countdown and 4-photo capture
5 frames, 7 filters and 16 stickers (stickers stay off the photos)
Editable caption and PNG download
Works on desktop, Android and iOS (Safari share sheet for saving)

How to use
Open the live page over https://.
Host: tap Create booth, allow the camera, and share the 4-digit code and page link.
Guest: open the same link, tap Enter code, type the code, and allow the camera.
Either person taps Take 4 photos (or presses Space).
Choose a frame, filter and stickers, then tap Download.

Tech
HTML, CSS and vanilla JavaScript (single file, no build step)
WebRTC for peer-to-peer video
PeerJS public server for code-based pairing only
Canvas API for capture, filters, frames and export
Deploy (GitHub Pages)
Upload index.html to a public repository.
Go to Settings → Pages, choose Deploy from a branch, select main and / (root), then save.
Open https://<username>.github.io/<repository>/.

Notes
The camera works only on https:// or localhost, not on file://.
The booth code is valid while the host's page stays open.
Strict networks or firewalls may block the direct video connection.
Use Chrome (Android) or Safari (iOS), not in-app browsers.
License

MIT
