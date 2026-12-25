# Floating Flower Garden

## Run locally

1. Install Node.js if it is not already installed.
2. Open a terminal in this folder.
3. Run `npm start`.
4. Open http://localhost:5173 in your browser.
5. Select **Your photo** to turn an image into a flower picture.

The page imports Three.js from jsDelivr, so an internet connection is required while it runs.

## Photo detail settings

In `index.html`, the photo-generation settings are near the top of the script:

- `PHOTO_PETALS = 25000` controls the target number of flower points.
- `W = 240` controls the image sampling width.
- The grid-based sampling distributes flowers evenly to reduce gaps and preserve detail.

For slower devices, reduce `PHOTO_PETALS` to 12000–18000.
