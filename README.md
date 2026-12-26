
# OTT Content Aggregator API

A backend project that aggregates OTT content information across multiple streaming platforms.

## Technology Stack

- Python
- FastAPI
- PostgreSQL
- SQLAlchemy
- Uvicorn
## My Contribution

### Riddhi Gupta | Backend Developer

**Internship:** Axlero  
**Module:** Movie & TV Show Management — Member 3  
**Project Type:** Collaborative Backend Development

As part of a seven-member development team, I contributed
to the design and implementation of the Movie and TV Show
Management module for the OTT Content Aggregator API.

### Key Responsibilities

- Developed RESTful APIs for managing movies and TV shows.
- Implemented CRUD (Create, Read, Update, Delete) operations.
- Designed request and response schemas using Pydantic.
- Implemented database operations using SQLAlchemy ORM.
- Integrated the module with PostgreSQL.
- Implemented input validation and HTTP error handling.
- Documented API endpoints using FastAPI's OpenAPI features.
- Collaborated through GitHub branches and pull requests.

### API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/titles/` | Create a movie or TV show |
| GET | `/titles/` | Retrieve all titles |
| GET | `/titles/{title_id}` | Retrieve a specific title |
| PUT | `/titles/{title_id}` | Update an existing title |
| DELETE | `/titles/{title_id}` | Delete a title |

### Skills Developed

- RESTful API Design
- Backend Development
- Relational Database Management
- Object-Relational Mapping (ORM)
- Data Validation and Error Handling
- Modular Software Architecture
- Git and GitHub Collaboration

### Technologies Used

`Python` `FastAPI` `PostgreSQL` `SQLAlchemy`
`Pydantic` `Uvicorn` `Git` `GitHub`

---


- Python
- FastAPI
- PostgreSQL
- SQLAlchemy
- Uvicorn

## Project Structure

```text
OTT Content Aggregator API/
│
├── app/
│   ├── database/
│   │   ├── base.py
│   │   └── connection.py
│   │
│   ├── models/
│   │   ├── user.py
│   │   ├── title.py
│   │   ├── genre.py
│   │   ├── platform.py
│   │   ├── associations.py
│   │   └── __init__.py
│   │
│   ├── main.py
│   └── __init__.py
│
├── tests/
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/Iniyavarshne22/OTT-Content-Aggregator-API.git
cd OTT-Content-Aggregator-API
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure environment variables

Create a `.env` file in the project root using `.env.example` as a template.

Add your local PostgreSQL database credentials.

### 6. Run the application

```bash
uvicorn app.main:app --reload
```

## API Documentation

Once the server is running, open:

- http://127.0.0.1:8000
- http://127.0.0.1:8000/docs

## Database Models

- User
- Title
- Genre
- Platform

## Database Relationships

- Titles and genres: Many-to-Many
- Titles and platforms: Many-to-Many

## Development Team

Seven-member development team.

## Project Status

Week 1: Initial project setup and database architecture.
