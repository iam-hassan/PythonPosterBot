# Python Poster Bot

![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4%20Vision-412991?logo=openai&logoColor=white)
![Pillow](https://img.shields.io/badge/Pillow-Image%20processing-3776AB?logo=python&logoColor=white)
![Live](https://img.shields.io/badge/Live-python--poster--bot.vercel.app-10B981?style=flat-square)

**Live app:** [python-poster-bot.vercel.app](https://python-poster-bot.vercel.app)

Upload a photo of a book cover, and the bot reads the title and author with GPT-4 Vision, writes a short blurb, and composes ready-to-post promotional posters by overlaying the text and image onto designed templates.

## Features

- **Vision-based extraction** — GPT-4 Vision reads title, author, and descriptive text from a book photo
- **Template-driven posters** — multiple pre-designed templates with predefined text positions (`text_positions.json`)
- **Image + text composition** — Pillow overlays the uploaded cover, wraps long lines, and chooses fonts per template
- **Multiple variants per request** — returns a set of generated posters in one call
- **React frontend** — upload, preview, and download generated posters

## How it works

```text
React frontend
   │  multipart upload (book image)
   ▼
POST /generate_posters   (Flask + Flask-CORS)
   ├─ analyze_book_image()       GPT-4 Vision → title, author, blurb
   ├─ overlay_text_on_template() Pillow → wrapped text at template positions
   ├─ overlay_image_on_template() cover image placement
   └─ writes static/output/*.png and returns URLs
```

## Getting started

### Backend

```bash
cd Backend
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

Create `Backend/.env`:

```env
OPENAI_API_KEY=sk-...
```

Run:

```bash
python app.py
```

Flask serves on `http://127.0.0.1:5000` (or `PORT` if set by your host). Generated files land in `Backend/static/output/`; templates live in `Backend/templates/`.

### Frontend

```bash
cd Frontend
npm install
npm start
```

Set the backend URL in the frontend config if you are not running it on localhost.

## API

| Method | Path | Body | Returns |
| --- | --- | --- | --- |
| `POST` | `/generate_posters` | `multipart/form-data` with the uploaded image | URLs of generated posters |

## Project structure

```text
PythonPosterBot/
├── Backend/
│   ├── app.py                 # Flask app, OpenAI call, Pillow composition
│   ├── text_positions.json    # Coordinates + font settings per template
│   ├── fonts/                 # Bundled TTF/OTF fonts
│   ├── templates/             # Poster template PNGs
│   ├── static/output/         # Generated posters
│   ├── requirements.txt
│   └── Procfile
└── Frontend/
    ├── package.json
    ├── public/
    └── src/
```

## Notes

- CORS in `app.py` is pinned to `https://python-poster-bot.vercel.app`; add your own origin to `origins` and `Access-Control-Allow-Origin` when hosting elsewhere.
- `Backend/.env` in this repository is a local development file; use your own key if it is missing or expired.
- Fonts are bundled so poster rendering works consistently across machines.
