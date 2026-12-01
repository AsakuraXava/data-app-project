# Store Dashboard

Command-line store dashboard built with Python and SQLAlchemy on top of PostgreSQL. It displays store counts, product catalog, and top customers, adds products, and processes orders inside a single transaction with stock validation.

## Tech Stack
- Python 3
- PostgreSQL
- SQLAlchemy
- psycopg2-binary
- python-dotenv

## Setup

1. Create and activate a virtual environment, then install dependencies:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Windows: .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
2. Create .env from .env.example and configure DATABASE_URL:

```bash
cp .env.example .env
```
3. Start PostgreSQL and load the schema and seed data:

```bash
docker start pg
docker exec -i pg psql -U postgres < schema.sql
docker exec -i pg psql -U postgres < seed.sql
```
4. Run the CLI dashboard:

```Bash
python dashboard.py
```
