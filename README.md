# Flou Dégradé

A small web tool that turns an image into a blurred, colorful background, ready to use as a wallpaper or banner.

**Live demo:** https://d-gradeur.onrender.com

## Features

- Import an image by clicking or drag and drop (PNG, JPG, WEBP, etc.)
- Adjust blur intensity, saturation, brightness and zoom
- Output formats: original, 1:1, 16:9, 9:16, 4:3, 3:2
- Real-time preview
- Page background adapts to the colors of the image
- PNG export
- Fully client-side processing: your image is never uploaded to a server

## Usage

1. Open the [live demo](https://d-gradeur.onrender.com).
2. Import an image.
3. Tweak the settings and pick a format.
4. Click "Télécharger" (Download).

The interface is in French.

## Run locally

No installation or dependencies: just open `index.html` in a browser.

## Built with

HTML, CSS and JavaScript, using the Canvas API.

## Compatibility

The blur effect relies on the Canvas context `filter` property, which is supported by Chrome, Edge and Firefox, but not enabled by default in Safari.
