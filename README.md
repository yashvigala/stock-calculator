# Stock Averaging Calculator
A standalone static calculator. No dependencies or backend.

## GitHub Pages
1. Create a public GitHub repository named `stock-calculator`.
2. Upload `index.html` and this README to the root of the `main` branch and commit.
3. Open Settings > Pages. Under Build and deployment, select Deploy from a branch, then `main` and `/ (root)`, and Save.
4. Once deployed, open the URL displayed in Settings > Pages (typically `https://YOUR-USERNAME.github.io/stock-calculator/`).

## Local use
Open index.html directly, or run `python -m http.server 8000` from this folder and open http://localhost:8000.

The calculator uses manually entered prices, whole shares, and local browser storage. It excludes fees and taxes. Enter your own holding details for any stock. No personal data is sent to a server by the calculator.

All fields start blank on first use. Clear all fields resets the calculator; later entries are saved only in the current browser.
