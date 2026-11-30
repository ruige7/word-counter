# Word Counter

A tiny, dependency-free word counter in a single HTML file. Open it in any
browser — no build step, no server, no tracking.

## What it counts

- Words
- Characters (with and without spaces)
- Sentences and paragraphs
- Estimated reading time (adjustable words-per-minute)
- Top 10 most frequent words, with a bar chart

## Usage

Open `index.html` in a browser, or serve the folder with any static server:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

Paste or type text and the stats update live. Buttons:

- **Copy text** — copies the current text to the clipboard
- **Clear** — empties the editor
- **Load sample** — fills in a short demo text

## License

MIT — do whatever you like with it.
