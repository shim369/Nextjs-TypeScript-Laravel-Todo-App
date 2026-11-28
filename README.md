# Next.js × Laravel Todo App

**English** | [日本語](README.ja.md)

![Screenshot](docs/screenshot.png)

A Todo app with a Next.js (TypeScript) frontend and a Laravel REST API.
The frontend and backend live together in this repository under `frontend/` and `backend/`.

| | Stack |
|---|---|
| frontend | Next.js 14 (App Router) / React 18 / TypeScript / axios |
| backend | Laravel 11 / PHP 8.2 / SQLite |

## API (backend)

| Method | Path | Description |
|---|---|---|
| GET | `/api/tasks` | List tasks |
| GET | `/api/get_task/{id}` | Get a task |
| POST | `/api/save_task` | Create a task |
| POST | `/api/update_task/{id}` | Update a task |
| DELETE | `/api/delete_task/{id}` | Delete a task |

## Getting started

```bash
# backend (http://127.0.0.1:8000)
cd backend
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve

# frontend (http://localhost:3000)
cd frontend
npm install
npm run dev
```

## History

This project started as separate `-Frontend` / `-Backend` repositories tied together with git submodules.
They were merged with `git subtree`, so the commit history from that period is preserved here.
