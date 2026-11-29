# CineVerseX

A Flask-based movie discovery and ticket-booking web application with a movie catalogue, theatre and show management, seat reservations, user accounts, ticket exports, reporting, and an administration workspace.

**Live demo:** https://cineversex.onrender.com

## Features
- Browse and search movies, view details, write reviews, and maintain a wishlist.
- Manage theatres, screens, movies, shows, users, settings, and activity through admin pages.
- Select seats, book shows, review booking history, cancel tickets, and download ticket PDFs.
- View payment records, revenue charts, analytics, and CSV reports.
- Register, sign in, manage profiles, and use supported account recovery and verification flows.
- Use SQLite for local development or PostgreSQL for deployed environments.

## Technology
| Area | Stack |
| --- | --- |
| Backend | Python, Flask |
| Data access | Flask-SQLAlchemy, Flask-Migrate |
| Database | SQLite / PostgreSQL |
| Authentication | Flask-Login, password authentication, optional Google OAuth |
| Frontend | Jinja, Bootstrap, HTML, CSS, JavaScript |
| Reports | QR codes, PDF generation, CSV exports |
| Deployment | Gunicorn, Render-compatible configuration |

## Run locally
Requirements: Python 3.10+, pip, and Git.

Windows PowerShell:
    git clone https://github.com/ChethanNGowda/CineVerseX.git
    cd CineVerseX
    python -m venv venv
    .\venv\Scripts\Activate.ps1
    pip install -r requirements.txt
    Copy-Item .env.example .env
    python backend/app.py

For macOS/Linux, activate with source venv/bin/activate and copy the environment file with cp .env.example .env.

Open http://127.0.0.1:5000.

## Configuration
Review .env.example. Common settings include SECRET_KEY, DATABASE_URL, Google OAuth credentials, OAuth redirect URI, and SMTP configuration. Never commit real credentials or production secrets. Use a strong secret key and configure OAuth redirect URLs for the deployed domain.

## Database
SQLite is suitable for local development. For PostgreSQL, set DATABASE_URL and apply migrations:

    flask --app backend.app db upgrade

The repository includes migrate_sqlite_to_postgres.py for migrating an existing local SQLite database. Review its options before running it against important data.

## Useful routes
| Route | Purpose |
| --- | --- |
| / | Home |
| /movies | Movie catalogue |
| /search | Movie search |
| /theaters | Theatre listing |
| /shows | Show listing |
| /wishlist | User wishlist |
| /booking-history | Booking history |
| /my-tickets | User tickets |
| /admin/dashboard | Admin dashboard |
| /admin/reports | Reporting hub |
| /health | Health check |

## Deployment checklist
- Set a strong SECRET_KEY and production DATABASE_URL.
- Configure SMTP and OAuth credentials only when those features are enabled.
- Apply database migrations during release setup.
- Use HTTPS and restrict allowed origins as appropriate.
- Do not deploy development accounts or sample credentials.
- Start with gunicorn backend.app:app when using the included deployment setup.

## Structure
    backend/       Flask application, models, routes, services, templates and static assets
    migrations/    Database migrations
    scripts/       Data preparation helpers
    requirements.txt
    migrate_sqlite_to_postgres.py

## Author
Developed by **Chethan N.** — https://github.com/ChethanNGowda

## License
See the repository for applicable licensing information.
