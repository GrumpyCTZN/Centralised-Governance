# Centralised Governance

Centralised Governance is a Flask web application that helps users discover requirements and application information for common government services in Nepal.

The app combines structured SQLite data with Groq-powered natural-language search to guide users toward citizenship, national identity card, driving licence, and passport services.

## Features

- Natural-language service search powered by Groq
- Dedicated information pages for common government services
- Requirements and required-document checklists
- Direct links to official application forms
- Missing-document guidance
- SQLite-backed service data
- Web SQL table viewer and query tool

## Supported Services

| Service | Application data |
| --- | --- |
| Citizenship | Eligibility, required documents, and application form |
| National ID (NID) | Eligibility, documents, biometrics, and application form |
| Driving Licence | Requirements, documents, trial prerequisites, and application form |
| Passport | Eligibility, documents, and official instructions |

## Technology

- Python 3
- Flask
- SQLite
- Groq Python SDK
- HTML, CSS, and JavaScript

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/GrumpyCTZN/Centralised-Governance.git
cd Centralised-Governance
```

### 2. Create a virtual environment

**macOS/Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows (PowerShell)**

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Configure Groq

Create a Groq API key in the [Groq Cloud Console](https://console.groq.com/keys), then add it to a file named `apikey.txt` in the project root:

```text
gsk-your-api-key
```

`apikey.txt` is excluded by `.gitignore` and must not be committed.

### 5. Run the application

```bash
python app.py
```

Open <http://127.0.0.1:5000>.

## Using the App

- Enter a natural-language request on the home page, for example: `I need to apply for a passport`.
- Browse services directly from **Common Services**.
- Follow links to official government application portals.
- Use `/tables` to inspect the local SQLite database and run read/write SQL queries.

## Project Structure

```text
app.py                 Flask routes and application entry point
llm.py                 Groq natural-language parsing
fetchdat.py            SQLite service-data queries
tables.py              Database table viewer and SQL endpoint
connect.py             SQLite connection helper
database.db            Included SQLite database
templates/             Jinja HTML templates
static/css/            Stylesheets
static/js/             Client-side JavaScript
static/images/         Logos and service sample images
scripts/seed.py        Optional database seeding script
```

## Database

The application uses `database.db` by default. SQLite database files are resolved relative to the current working directory, so run the app from the repository root.

The main service table is `DOCUMENT_DETAILS`, which stores:

- Document name
- Basic requirements
- Required documents
- Official application form URL

## Development

The Flask development server has debug mode enabled in `app.py`:

```bash
python app.py
```

For a one-off environment with debug disabled, use:

```bash
flask --app app run
```

## Security and Data Notes

- This project is for guidance and may contain sample or incomplete government information.
- Always verify requirements and official application links with the relevant Nepal government agency.
- Do not expose `apikey.txt` or commit API credentials.
- The `/tables` and `/execute_sql` interfaces are development tools and can modify the database if accessed inappropriately. Do not expose them publicly without authentication and authorization.

## Contributing

1. Create a feature branch.
2. Make and test your changes.
3. Keep service names and database mappings consistent across `app.py`, `fetchdat.py`, and `llm.py`.
4. Open a pull request with a clear summary and test steps.
