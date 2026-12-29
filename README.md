# ESP32 Flasher

Flash ESP32 projects straight from Chrome or Edge (Web Serial):
https://piekjay-gif.github.io/esp32-flasher/

This repo is generated automatically by `maak_flasher_site.py`
(do not edit by hand). Structure:

- `index.html` - the flasher page (design, chip check, log)
- `esptool.js` - esptool-js bundle
- `firmware/manifest.json` - firmware parts and chunks per project
- `firmware/<project>/*.b64` - firmware as base64 text in chunks;
  the page fetches them, joins them and verifies size and SHA-256
  before flashing
