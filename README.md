# Notes App

This is a simple vibe coded notes app built as a small full stack project to practice working with a frontend, backend, and database together.

It lets you create, view, edit, and delete notes from a browser UI. The frontend is kept minimal on purpose, and the backend exposes simple REST APIs that talk to a PostgreSQL database.

## What the app does

The app is a basic CRUD notes system:

- create a note
- view all notes
- edit an existing note
- delete a note

Notes are shown in reverse chronological order, so the newest notes appear first.

## Tech stack

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Python Flask
- **Database:** PostgreSQL
- **Containerization:** Docker
- **Proxy/Web server:** Nginx
- **Secrets management:** AWS Secrets Manager

## Prerequisites

Before running the app, make sure you have:

- Docker installed  
- A running PostgreSQL database  
- AWS credentials configured  
- An AWS Secrets Manager secret containing the database password  

## Architecture

The app has a simple 3-part structure:

### Frontend
The frontend is a single static `index.html` page served by Nginx. It uses JavaScript `fetch()` calls to talk to the backend API.

### Backend
The backend is a Flask app that exposes REST endpoints for notes. It also creates the database table if it does not already exist.

### Database
The app stores notes in PostgreSQL. Each note has:

- `id`
- `title`
- `content`
- `created_at`

The database password is fetched from AWS Secrets Manager instead of being hardcoded.

## Project structure

```bash
├── README.md
├── backend
│   ├── Dockerfile
│   ├── app.py
│   ├── db.py
│   └── requirements.txt
└── frontend
    ├── Dockerfile
    ├── index.html
    └── nginx.conf


## Backend Details

The Flask backend provides these routes:

- `GET /health` → health check  
- `GET /api/notes` → get all notes  
- `POST /api/notes` → create a note  
- `PUT /api/notes/<id>` → update a note  
- `DELETE /api/notes/<id>` → delete a note  


## Database Connection

`db.py` reads these environment variables:

- `DB_HOST`
- `DB_PORT`
- `DB_NAME`
- `DB_USER`
- `DB_SECRET_ARN`
- `AWS_REGION`

It uses AWS Secrets Manager to fetch the database password and then connects to PostgreSQL using `psycopg2`.


## Frontend Details

The frontend is a single-page app written in plain HTML, CSS, and JavaScript.

It does the following:

- Loads notes when the page opens  
- Sends new notes to the backend  
- Fills the form when editing a note  
- Refreshes the list after create, update, or delete actions  

Nginx is used to serve the static page and proxy `/api` requests to the backend.


## Environment Variables

### Backend

- `DB_HOST`
- `DB_PORT` (default: 5432)
- `DB_NAME`
- `DB_USER`
- `DB_SECRET_ARN`
- `AWS_REGION`

### Frontend

- `BACKEND_URL`  
  Example: `http://backend:5000`


## Run Locally Without Docker

### 1. Install backend dependencies

```bash
cd backend
pip install -r requirements.txt


### 2. Set environment variables
```bash
export DB_HOST=your-db-host
export DB_PORT=5432
export DB_NAME=your-db-name
export DB_USER=your-db-user
export DB_SECRET_ARN=your-secret-arn
export AWS_REGION=your-region

### 3. Run the backend
```bash
python app.py

# backend will be running on http://localhost:5000

## Run with Docker

### Build backend image

```bash
cd backend
docker build -t notes-backend .

### Build frontend image
```bash
cd frontend
docker build -t notes-frontend .

### Run containers
```bash
docker run -d \
  -p 5000:5000 \
  -e DB_HOST=your-db-host \
  -e DB_PORT=5432 \
  -e DB_NAME=your-db-name \
  -e DB_USER=your-db-user \
  -e DB_SECRET_ARN=your-secret-arn \
  -e AWS_REGION=your-region \
  notes-backend

### Run frontend container
```bash
docker run -d \
  -p 80:80 \
  -e BACKEND_URL=http://localhost:5000 \
  notes-frontend

# The frontend will be available at http://localhost 


## How It Works (Flow)

1. User opens the frontend in the browser  
2. Frontend calls `/api/notes`  
3. Nginx proxies the request to backend  
4. Backend talks to PostgreSQL  
5. Response comes back to frontend  
6. UI updates  


## Limitations

- No authentication  
- No authorization  
- Minimal validation  
- No pagination or search  
- No tests  
- No logging/monitoring  


## Future Improvements

- Add authentication (JWT)  
- Add CI/CD  


## Summary

A simple vibe-coded full-stack notes app using Flask, PostgreSQL, Nginx, Docker, and AWS Secrets Manager. Built mainly for learning and experimenting with real-world architecture.


## Author

Md Omer Farooq  
LinkedIn: https://www.linkedin.com/in/mdomerfarooq/

## Contact

For any questions, feedback, or collaboration:

- Email: farooqomarfarooqomar@gmail.com

