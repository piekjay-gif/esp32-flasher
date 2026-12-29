# ESP32 Flasher

Flash ESP32-projecten direct vanuit Chrome of Edge (Web Serial):
https://piekjay-gif.github.io/esp32-flasher/

Deze repo wordt automatisch gegenereerd door `maak_flasher_site.py`
(niet met de hand bewerken). Structuur:

- `index.html` - de flasher-pagina (ontwerp, chipcontrole, log)
- `esptool.js` - esptool-js bundle
- `firmware/manifest.json` - per project de firmware-delen en chunks
- `firmware/<project>/*.b64` - firmware als base64-tekst in chunks;
  de pagina haalt ze via fetch() op, voegt ze samen en controleert
  grootte en SHA-256 voordat er geflasht wordt
