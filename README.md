# MSE Practice (front-end only)

A tiny web app to practice computing Mean Squared Error (MSE) for simple models:

- Constant model: y = b
- Proportional model: y = a·x

The app randomly generates 2–3 data points and a simple equation, and shows a revealable solution with predictions, residuals, squared errors, and the MSE.

## How to use

1. Open `index.html` in your browser. No build or server required.
2. Click "New problem" to generate a fresh exercise.
3. Compute the MSE by hand or with a calculator. When ready, click "Reveal solution" to check your work.

Keyboard shortcuts:

- `N` — New problem
- `S` — Toggle solution

## Optional: run a local static server

If you prefer to serve the file locally (for example to preserve the shareable link in the address bar), you can use Python's simple HTTP server:

```bash
python3 -m http.server 8080
```

Then open http://localhost:8080 in your browser and navigate to `index.html`.

## Shareable links

Each generated problem encodes its data points and model in the URL query string. Copy the URL from your browser to share the exact problem shown.

## Notes

- This is a single-file app using only HTML, CSS, and vanilla JavaScript.
- Points are integer-valued within the chosen range; predictions are computed from the displayed model `y = b` or `y = a·x`.
- Solutions display both a fractional MSE (SSE / n) and a decimal value.