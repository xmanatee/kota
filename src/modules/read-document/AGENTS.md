# Read Document Module

- Uses system tools (`pdftotext`, `textutil`, `pandoc`) — no npm dependencies.
- Falls back gracefully when a required system tool is not installed; does not install system dependencies itself.
- Does not own web page fetching or HTML scraping (that belongs in `web-access/`).
