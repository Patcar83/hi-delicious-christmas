# Hi Delicious Christmas AR greeting

Customers scan the QR sticker on the box, tap "Find Santa", and point the camera at the same sticker: a 3D Santa stands on the box, greets them, sings, then offers a gift code and the menu link.

- `index.html` – the AR page. Edit the `CFG` block (menu link, code, offer text).
- `marker.png` / `stickers-A4.pdf` – the sticker (QR + AR marker). Print at 5–8 cm, stick it flat on the lid.
- `targets.mind` – tracking data compiled from `marker.png`. If the sticker art changes, it must be recompiled.
- Built with A-Frame 1.5.0 and MindAR 1.2.5 (both MIT).
