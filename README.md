# Mitti Mitra (मिट्टी मित्र)

Soil speaks, the farmer listens. Mitti Mitra is an offline-first, Hindi-first web app (PWA) for small farmers:

- **Soil pH check** - scan the printed colour test strip with the phone camera; the app reads the colour against a calibrated chart and speaks the result in Hindi.
- **Leaf pest/disease check** - point the camera at a leaf; a small on-device model (MobileNetV2, ONNX Runtime Web) identifies common diseases across 10 crops and gives cause and cure in Hindi, with voice output.

Everything runs on the phone itself. No internet, no account, no server needed after the page loads once. An optional online AI layer exists but stays off by default; it only works with your own API key, entered in the app and stored only on your device.

Built as my solo entry for **Design for Bharat 2027** (MY Bharat, Ministry of Youth Affairs), Smart Agriculture category, Registration ID DFB|MP|00110. Shortlisted and exhibited at the Madhya Pradesh state-level exhibition, TT Nagar Stadium, Bhopal, December 2026.

## Run it

The app is a single static page. Any static file server works:

```
python3 -m http.server 8000
# open http://localhost:8000 on your phone or desktop Chrome
```

Or just host this folder on any static host (Netlify, GitHub Pages, etc.). On a phone, use "Add to Home Screen" to install it as an app; after the first load it works fully offline.

`sheet.html` is the printable demo sheet (sample soil strips and leaves) used for the exhibition demo.

## Status and honest limits

Prototype, built and demoed at the exhibition. Not agronomic advice.

- The leaf model is right about 2 out of 3 times on real field photos (better on wheat). It refuses photos it cannot place.
- The cause/cure text has not been reviewed by an agronomist.
- The pH reading depends on print quality and lighting; always calibrate with the grey card on the strip.

## Credits

- Leaf model trained on the [PlantVillage](https://github.com/spMohanty/PlantVillage-Dataset) dataset.
- [ONNX Runtime Web](https://github.com/microsoft/onnxruntime) for on-device inference; MobileNetV2 backbone (PyTorch).
- Photos from [Pexels](https://www.pexels.com/) (free licence).
- Hindi voice: pre-generated audio clips bundled in the app, with the phone's speech synthesis as fallback.

## Licence

MIT (see LICENSE). The bundled leaf model is a demo asset trained on PlantVillage data; check the dataset's own terms before reuse.
