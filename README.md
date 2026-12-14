# Guy Forces His Wife to Dress in a Garbage Bag for the Next Three Years

A preservation-focused reconstruction of the archived website captured on **September 3, 2017 at 22:02:46 UTC**.

**Click <a href="https://adevnameddell.github.io/guyforceshiswifetodressinagarbagebagforthenextthreeyears.com/" target="_blank" rel="noopener noreferrer">here</a> to see the site online**

This project preserves the original website as a static site. The aim is to retain its original presentation, slideshow, photographs, audio, and overall layout while making the recovered material usable in current browsers.

## Project files

- `index.html` — Main page and slideshow setup
- `fadeslideshow.js` — Original slideshow script
- `jquery-1.7.2.js` — Locally included jQuery dependency recovered from a later capture of the same domain
- `images/` — 20 recovered slideshow photographs
- `Garbage Bag.mp3` — Recovered audio track
- `preservation/` — Original extracted files and preservation notes

The page retains its black background and centered 470 × 625 slideshow. The audio is configured to loop at 50% volume. Browsers may block autoplay until the visitor interacts with the page; clicking or pressing a key starts playback if autoplay is blocked.

## Or Run locally

No build tools, package manager, or external framework is required. The project can be served with Python's built-in HTTP server.

```bash
py -m http.server 8000
```

Then open <http://localhost:8000> in a browser.

You can also open `index.html` directly, although using a local server is recommended for consistent browser behaviour.

## Preservation and ownership notice

This is an independent, unofficial preservation project created for historical, archival, and educational purposes. It is not an official website and is not affiliated with, endorsed by, or sponsored by the original site's creator, the television series *How I Met Your Mother*, its creators, production companies, studios, networks, or broadcasters.

The website, its name, original text, photographs, audio, design, and all associated intellectual property remain the property of their respective creators and rights holders. No ownership of, or claim to, those materials is made by this project. The reconstruction documents and preserves the historical presentation of the archived website; it does not imply permission, endorsement, or transfer of rights.

If a rights holder has a concern about material included in this preservation project, please contact the project maintainer.

## Notes

- Recovered photographs and audio are stored locally so the page does not depend on the original external asset URLs.
- The original page used a legacy hidden audio embed. It has been replaced with an HTML audio element because modern browsers do not support that legacy embed consistently.
- The original jQuery 1.3.2 CDN dependency was not present in the selected extraction. The package uses the recovered jQuery 1.7.2 file from a later capture of the same domain.
- The original slideshow script and photographs are retained. The recovered optional slideshow control images (`x.png`, `restore.png`, and `loading.gif`) were not available in the selected archive captures.
- The original extracted source files are retained under `preservation/original-extraction/`. The preservation footer is the only added visible page content.
