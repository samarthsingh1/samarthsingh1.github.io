# samarthsingh1.github.io

Personal portfolio of Samarth Singh, software engineer at Intuit. Live at **https://samarthsingh1.github.io/**.

## What's here

| File | Purpose |
| --- | --- |
| `index.html` | The whole site: markup, styles and scripts in one file, no build step |
| `profile.webp`, `profile-480.jpg` | Headshot (WebP with a JPEG fallback) |
| `robots.txt`, `sitemap.xml`, `llms.txt` | Search engine and AI crawler hints |

## Run locally

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Notes

- Dark theme by default; the sun/moon button switches to light and remembers the choice.
- The hero chart is drawn on a `<canvas>` from code characters. It pauses when off screen, has a Pause motion button, and stays still for visitors who prefer reduced motion.
- Fonts: JetBrains Mono from Google Fonts for headings; the system sans-serif for body text.
