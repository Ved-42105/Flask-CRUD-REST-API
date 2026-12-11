# Flask CRUD REST API

A beginner-friendly REST API built with **Python, Flask, Flask-SQLAlchemy, and SQLite**. The API manages travel destinations and stores their data in a relational SQLite database.

## Features

- Create a destination.
- Retrieve all destinations.
- Retrieve a destination by its ID.
- Update an existing destination.
- Delete a destination.
- Return data and responses in JSON format.
- Return `404` when a requested destination does not exist.

## Tech stack

- Python
- Flask
- Flask-SQLAlchemy
- SQLite
- REST and JSON

## Project structure

```text
Flask-CRUD-REST-API/
├── app.py
├── requirements.txt
├── .gitignore
└── README.md
```

The SQLite database is created automatically when the application starts. Local database files and virtual environments are intentionally excluded from Git.

## Setup and run

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd Flask-CRUD-REST-API
```

### 2. Create and activate a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the server

```bash
python app.py
```

The API runs locally at `http://127.0.0.1:5000`.

## API endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Check that the API is running |
| GET | `/destinations` | Get all destinations |
| GET | `/destinations/<id>` | Get one destination by ID |
| POST | `/destinations` | Create a destination |
| PUT | `/destinations/<id>` | Update a destination |
| DELETE | `/destinations/<id>` | Delete a destination |

## Example requests

### Create a destination

`POST /destinations`

```json
{
  "destination": "Pune",
  "country": "India",
  "rating": 4.5
}
```

### Get all destinations

`GET /destinations`

### Update a destination

`PUT /destinations/1`

```json
{
  "rating": 4.8
}
```

### Delete a destination

`DELETE /destinations/1`

Send JSON request bodies with the `Content-Type: application/json` header. You can test the endpoints using Postman or `curl`.

## Database

The project uses SQLite through Flask-SQLAlchemy. The `Destination` model contains:

- `id` — integer primary key
- `destination` — destination name
- `country` — country name
- `rating` — numeric rating

The database tables are created automatically by `db.create_all()` when the application starts.

## Note

This is a learning project demonstrating REST API routes, CRUD operations, JSON responses, and database integration. The development server is configured with debug mode disabled by default. Add input validation, authentication, migrations, and production deployment configuration before using it in a production environment.
