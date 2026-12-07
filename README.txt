# SHABIR REAL RACING 3D — Version 1

## Included
- `index.html`: playable Three.js 3D racing prototype
- `manifest.webmanifest`: installable web app metadata
- `sw.js`: caches the local game shell for repeat visits

## Run
Upload all three files to the root of a GitHub repository, enable GitHub Pages, and open the published HTTPS URL on Android Chrome.

## Controls
- Left / Right: steer
- Gas: accelerate
- Brake: slow down
- Nitro: temporary boost
- Keyboard: arrow keys / WASD, Space for nitro

## Important scope
This is a playable Version 1 prototype, not a finished AAA racing game. It has a generated city highway, player car, rival AI car, traffic, speed, distance, steering, braking and nitro. Online multiplayer, real licensed car models, advanced physics, full open-world exploration, rain simulation and production-quality audio are not implemented in this starter version.

## Android APK
The easiest mobile-only route is to publish the website first, then package the HTTPS game URL inside an Android WebView app using an Android app builder that supports WebView and APK export. Enable JavaScript and DOM storage, use landscape orientation, and allow internet access. Test the hosted game in Chrome before packaging it. Do not put private keys or passwords in the HTML files.

## Performance
Use landscape mode. If the phone heats up or the frame rate drops, reduce Chrome's background apps and close other tabs. The renderer limits pixel ratio to reduce GPU load.
