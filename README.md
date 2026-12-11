# Job-Market

Scores job postings for **ghost-job risk**, so you can tell which listings are likely to get a reply before you spend an evening on an application.

> **Status: working prototype.** The scoring formula and UI run, but the community data is whatever users report to your own Supabase project. There is no hosted instance and no public statistics.

## What it does

- **Truth Score** for a posting, from `(0.4 × age) + (0.4 × community response rate) − (0.2 × ghost signal)`. See [`lib/truthScore.ts`](lib/truthScore.ts).
- **Ghost-risk label** (low, medium, high) with a short explanation written by Gemini.
- **Community reports.** Users can report ghosting on a company; reports feed the response-rate part of the score.
- **Chrome extension** ([`extension/`](extension/README.md)) that overlays the score on LinkedIn job pages.
- **Job discovery and matching** through a Flask backend ([`app.py`](app.py)) and Python scrapers in [`scripts/`](scripts).

## Stack

| Part | Tech |
|---|---|
| UI and API routes | Next.js 15, React 19, Tailwind, Framer Motion |
| Data | Supabase (schema in [`supabase/schema.sql`](supabase/schema.sql)) |
| AI | Google Gemini for explanations, Tavily for web signals |
| Backend and scrapers | Flask, Playwright, BeautifulSoup, LangChain, optional local Ollama |

## Run it locally

You need Node 20+, Python 3.9+, and free Supabase, Gemini and Tavily accounts. [`SETUP.md`](SETUP.md) walks through each one, including the environment variables the app reads.

```bash
npm install
npm run dev            # UI on http://localhost:3000

# optional: Python backend and scrapers
pip install -r scripts/requirements.txt
playwright install
python app.py
```

Load the extension from `chrome://extensions` (Developer mode, "Load unpacked", choose `extension/`).

## Known limits

- No tests for the scoring code yet.
- The scrapers target LinkedIn, Indeed and Glassdoor. Scraping may violate those sites' terms of service; use them at your own risk and for personal research only.
- Some UI panels show mock data from [`lib/mockData.ts`](lib/mockData.ts) until real reports exist.

## Contributing

Issues and pull requests are welcome. A good first contribution is unit tests for `lib/truthScore.ts`.

## License

No license has been added yet, so the code is all rights reserved for now.
