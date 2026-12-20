# gitedelacalade

Website of the Gîte de la Calade, live at https://terredusoleil.fr (Cloudflare Workers, see `wrangler.jsonc`).

## Editing texts or layout

**Edit `src/index.html`, never the pages in `website/`.** German text sits in the HTML,
English and French texts in the `const T={en:{…},fr:{…}}` block in the same file.
Then generate the three language pages and commit everything:

```bash
python3 scripts/build_languages.py
```

| URL | File | Language |
|---|---|---|
| https://terredusoleil.fr/ | `website/index.html` | French (main) |
| https://terredusoleil.fr/de/ | `website/de/index.html` | German |
| https://terredusoleil.fr/en/ | `website/en/index.html` | English |

The script needs Python 3 and BeautifulSoup (`pip install beautifulsoup4`).

Other files in `website/`: `mentions-legales.html` (legal notice & privacy, FR/DE/EN),
`_headers` (security headers), `_redirects`, `sitemap.xml`, `robots.txt`, `llms.txt`.
