# 🏗️ BuildPlanWizard

**AI-assisted building plan approval.** Upload an architectural floor plan (PDF or image) and BuildPlanWizard uses Google Gemini to read the drawing, extracts key measurements, checks them against building-code rules and returns a pass/fail report with a reason for every rule.

> Currently Built for Punjab municipal-style building bye-laws (dimensions in feet/inches/metres, rules defaulting to Punjab).

---

## Table of Contents

- [Features](#features)
- [How It Works](#how-it-works)
- [Rules Checked](#rules-checked)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Deployment (Render)](#deployment-render)
- [Web Routes](#web-routes)
- [Evaluating Extraction Accuracy](#evaluating-extraction-accuracy)
- [Customizing Rules](#customizing-rules)
- [Known Limitations](#known-limitations)

---

## Features

- 📄 **Upload plans** as PDF or image (16 MB max)
- 🤖 **AI extraction** of plot area, covered area, FAR, setbacks, rooms, staircase, floors, plinth and building height using Gemini 2.5 Pro
- ✅ **Automated rule verification** with per-rule `Pass` / `Fail`.
- ⏳ **Background analysis** with a live progress page so uploads don't block the browser
- 🗂️ **User accounts** with registration, login, city selection and a history of past submissions
- 💬 **Feedback** on reports from users with an all-feedback view
- 🔑 **API key rotation**: supports up to three Gemini keys and falls back automatically
- 🗄️ **SQLite locally, PostgreSQL in production**: switches automatically via `DATABASE_URL`

---

## How It Works

```
 Upload PDF/Image
        │
        ▼
 PDF → image (pdf2image + Poppler, 300 DPI)
        │
        ▼
 Segmentation / preprocessing
        │
        ▼
 Gemini extractors (one prompt per topic)
   ├─ Area        → plot area, covered area, FAR
   ├─ Rooms       → bedroom, drawing room, study, store, kitchen
   ├─ Setbacks    → front/rear/side setbacks, number of floors
   ├─ Staircase   → riser, tread, width
   └─ Height etc. → plinth, building height, kitchen & bathroom types
        │
        ▼
 Rule verifier (pure Python, deterministic)
        │
        ▼
 Report: overall status + per-rule results
```

The AI is used **only to read the drawing**. The pass/fail decision itself is made by plain Python rules in `src/core/check_rules.py` so verdicts are deterministic and auditable. If an extraction fails, the related rule is marked `Fail` with the reason "extraction failed" rather than silently skipped.

---

## Rules Checked

| # | Rule | Criterion |
|---|------|-----------|
| 1 | **Ground coverage** | Covered area must not exceed a slab-based maximum for the plot size (e.g. 70% up to 150 m², tapering for larger plots) |
| 2 | **FAR** | Floor Area Ratio checked against permitted value |
| 3–6 | **Room dimensions** | Minimum area and width per room type (see below) |
| 6.1 | **Bathroom categories** | Bathroom / water closet / combined bath-WC classification |
| 7 | **Staircase** | Width ≥ 0.90 m, tread ≥ 0.25 m, riser ≤ 0.19 m |
| 8 | **Plinth level** | ≤ 0.9 m |
| 9 | **Building height** | Checked against permitted height (relative to plinth) |
| – | **Floor count** | Maximum 3 floors |

**Minimum room sizes**

| Room | Min. area (m²) | Min. width (m) |
|------|---------------:|---------------:|
| Bedroom / Drawing room / Study | 9.5 | 2.4 |
| Kitchen | 5.0 | 1.8 |
| Store | 3.0 | 1.2 |
| Bathroom | 1.8 | 1.2 |
| Combined bath + WC | 2.8 | 1.2 |
| Water closet | 1.2 | 0.9 |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Flask 2.3, Gunicorn |
| AI | Google Gemini 2.5 Pro (`google-generativeai`) |
| PDF / image | pdf2image + Poppler, PyMuPDF, Pillow, OpenCV, NumPy |
| Database | SQLite (local) / PostgreSQL via `psycopg2` (production) |
| Hosting | Render (`render.yaml` included) |
| Python | 3.10 |

---

## Project Structure

```
buildplanwizard/
├── run_app.py              # Local entry point (loads .env, starts Flask)
├── evals.py                # Dev-only: exports extraction output to CSV
├── render.yaml             # Render deployment config
├── requirements.txt
├── runtime.txt             # Python version for hosting
│
├── src/
│   ├── core/
│   │   ├── check_rules.py  # Building-code rules and validation logic
│   │   ├── config_map.py   # Gemini keys/model config, paths, constants
│   │   ├── remove_zeros.py # Post-processing for extracted values
│   │   └── utils.py        # Image encoding, JSON cleanup helpers
│   ├── extractors/         # One extractor class per data group
│   │   ├── base_extractor.py
│   │   ├── area_extraction.py
│   │   ├── room_extraction.py
│   │   ├── setback_floors_extraction.py
│   │   ├── staircase_extraction.py
│   │   └── height_kitchen_bathroom_extraction.py
│   └── prompts/            # Gemini prompts (*.prompt), editable without code changes
│
└── web/
    ├── app.py              # Flask app factory, DB init, route registration
    ├── routes.py           # All HTTP routes
    ├── analysis.py         # Orchestrates PDF → extraction → validation
    ├── buildplanwizard.py  # PDF reading, segmentation, extractor wiring
    ├── rule_verifier.py    # Rule verification used by the web layer
    ├── database.py         # SQLite/PostgreSQL abstraction and schema
    ├── worker.py           # Optional standalone job worker
    └── templates/          # Jinja2 HTML templates
```

---

## Getting Started

### Prerequisites

- Python **3.10**
- A **Google Gemini API key**: get one at [ai.google.dev](https://ai.google.dev/)
- **Poppler** (needed by `pdf2image` to read PDFs)

### 1. Clone and install

```bash
git clone <your-repo-url>
cd buildplanapprove

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

### 2. Install Poppler

| OS | Command |
|----|---------|
| Ubuntu / Debian | `sudo apt-get install poppler-utils` |
| macOS | `brew install poppler` |
| Windows | Download [Poppler for Windows](https://github.com/oschwartz10612/poppler-windows/releases), unzip, and add its `Library/bin` folder to your `PATH` |

### 3. Configure environment

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_gemini_api_key_here
SECRET_KEY=change-me-to-a-long-random-string  # optional
FLASK_DEBUG=true
```

### 4. Run

```bash
python run_app.py
```

Open **http://localhost:5000**, register an account, and upload a plan.

On first run, the SQLite database is created automatically at `web/database.db`.

---

## Configuration

| Variable | Required | Description |
|----------|:--------:|-------------|
| `GEMINI_API_KEY` | ✅ | Primary Gemini API key. The app refuses to start without at least one key |
| `GEMINI_API_KEY_2`, `GEMINI_API_KEY_3` | ❌ | Backup keys, tried in order if the primary fails |
| `SECRET_KEY` | ✅ (prod) | Flask session secret. **Always set this in production** |
| `DATABASE_URL` | ❌ | PostgreSQL connection string. If unset, SQLite is used |
| `FLASK_DEBUG` | ❌ | `true` enables debug mode (default `false`) |
| `PORT` | ❌ | Port to listen on (default `5000`) |
| `PROJECT_ROOT` | ❌ | Override the project root path |
| `ANALYSIS_JOB_POLL_SECONDS` | ❌ | Poll interval for `web/worker.py` (default `3`) |
| `IS_LOCAL` | ❌ | `true` enables CSV export of extraction results (dev only) |

---

## Deployment (Render)

A `render.yaml` is included:

```yaml
services:
  - type: web
    name: buildplanwizard
    runtime: python
    buildCommand: pip install -r requirements.txt
    startCommand: gunicorn web.app:app --timeout 300 --workers 1
```

1. Create a **PostgreSQL** database on Render and copy its connection URL.
2. Create a **Web Service** from your repo.
3. Set environment variables: `GEMINI_API_KEY`, `SECRET_KEY`, `DATABASE_URL`, and `FLASK_DEBUG=false`.
4. Make sure Poppler is available on the host (`poppler-utils`), as it is required for PDF conversion on Linux.

> The long `--timeout 300` is intentional, since AI extraction on large plans can take a while.

---

## Web Routes

| Route | Purpose |
|-------|---------|
| `/`, `/welcome` | Landing page |
| `/register`, `/login`, `/logout` | Account management |
| `/change_city` | Update the user's city |
| `/upload_map` | Upload a plan and start analysis |
| `/analysis_progress/<id>` | Live progress page |
| `/check_analysis_status/<id>` | JSON status endpoint polled by the progress page |
| `/view_report/<id>` | Full rule-by-rule report |
| `/history` | A user's past submissions |
| `/map_image/<id>` | Serves the uploaded plan |
| `/submit_feedback`, `/view_feedback/<id>`, `/all_feedback` | Feedback on reports |
| `/payment/<id>`, `/confirm_payment/<id>` | Payment flow (see [limitations](#known-limitations)) |

---

## Evaluating Extraction Accuracy

`evals.py` appends each run's extracted variables to `evals_output.csv`, so you can compare AI output against ground truth across many plans.

```bash
IS_LOCAL=true python run_app.py
```

> ⚠️ Never set `IS_LOCAL` on a deployed server.

---

## Customizing Rules

- **Change thresholds** (room sizes, staircase limits, floor count, plinth height): edit `ROOM_RULES`, `MAX_PERMITTED_FLOORS`, and the individual `check_*` functions in `src/core/check_rules.py`.
- **Change coverage slabs:** edit `calculate_max_coverage()`.
- **Improve extraction:** tune the prompts in `src/prompts/*.prompt`. No code changes are needed.
- **Swap the AI model:** change `gemini_model` in `src/core/config_map.py`.
- **Add a new rule:** add a field to the relevant prompt and extractor, write a `check_*` function that returns `(passed, logs, structured)`, and register it in `process_rooms()`.

---

## Known Limitations

- **AI reads can be wrong.** Hand-drawn, low-resolution, or cluttered plans may produce incorrect or missing values. Treat results as a pre-screening aid, **not** an official approval.
- **Rules are a subset** of real municipal bye-laws and are currently tuned for Punjab-style norms. Verify against your local authority's current regulations.
- **Payment is a placeholder.** The payment page exists (₹50), but uploads are currently auto-marked as paid.
- **Analysis runs in an in-process thread** on the web server. `web/worker.py` is an optional separate worker for a more robust job queue.
- **Single worker** on the free Render tier, so concurrent analyses are limited by memory.

---

