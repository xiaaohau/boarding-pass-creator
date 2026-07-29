# Boarding Pass Creator

A browser-based generator for IATA BCBP-style test payloads and PDF417 or QR barcode previews.

## Live site

The app is deployed with GitHub Pages:

<https://xiaaohau.github.io/boarding-pass-creator/>

## Run locally

Open `index.html` directly in a browser, or serve the directory with a local static HTTP server:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Testing and data notice

This project is intended only for developer testing and scanner or application validation. Do not enter real passenger information.

The app runs locally in the browser, but generated payloads are sent to the OrcaScan barcode image endpoint as a URL parameter to render the barcode preview.
