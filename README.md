# FFQRCG — Free Fucking QR Code Generator

A dead-simple, single-file QR code generator. Paste a link, get an SVG. That's it.

No build step, no tracking, no cost — just one `.html` file you can open in any browser.

## Features

- Paste any link or text and get a QR code in real time
- Download the result as a clean, scalable **SVG**
- Choose the **error-correction level** (L / M / Q / H) with an inline explanation
- **Invert colors** toggle (black-on-white ↔ white-on-black)
- Warm bakery-cream UI, Inter typeface

## Usage

Open `qr-generator.html` in your browser. Paste a link, then hit **Download SVG**.

Or host it anywhere static (GitHub Pages, Netlify, an S3 bucket) — it's a single file.

## How it works

QR generation runs entirely in the browser via [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (loaded from CDN). The SVG is built by hand from the QR module grid, so the output is crisp at any size.

> Note: inverted (light-on-dark) codes look cool but some scanners struggle with them. For reliable scanning, keep the default black-on-white.

## License

MIT — do whatever you want.
