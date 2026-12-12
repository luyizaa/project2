---
title: "Project 2"
---

## 1. Laravel REST API
| At least 10 resource endpoints work, using my own Project 1 domain, with validated input and JSON errors
| Eloquent models, migrations, and seeders (no raw SQL for application data)
| Sanctum: login and logout work, and at least 2 of the 10 endpoints are protected (`401` for a missing or invalid token)

- Errors return JSON with proper status codes (`404`, `422`, ...).
- Endpoints (and any changes from Project 1):
  - `GET /api/students`, `GET /api/students/{id}`, `POST /api/students`, `PUT /api/students/{id}`, `DELETE /api/students/{id}`
  - `GET /api/courses`, `GET /api/courses/{id}`, `POST /api/courses`, `PUT /api/courses/{id}`, `DELETE /api/courses/{id}`
  - Changes: URLs now start with `/api`; the fixed token was replaced by Sanctum tokens.
- Models and tables: models `Student`, `Course`, `User`; tables `students`, `courses`, `users`, `personal_access_tokens`
- Protected endpoints: `DELETE /api/students/{id}`, `DELETE /api/courses/{id}` (`POST /api/logout` is also protected but is not one of the 10)


## 2. API Tests
| `code/test_curl.sh` tests all endpoints and login, and each protected endpoint with a valid, a missing, and an invalid token
| `code/api-src/public/test_client.html` does the same and is opened through nginx (`http://localhost:8000/test_client.html`), not `file://`


## 3. Docker, NGINX, and `setup.sh`
| `docker-compose.yml` runs nginx, php (PHP-FPM), and mysql; MySQL has a healthcheck and php waits for it; Laravel `^13.0`, PHP `8.4-fpm`, and MySQL `8.0` are pinned; `env.example` has demo `MYSQL_*` values only, and `setup.sh` creates the Laravel `.env` with matching `DB_*` values; my API responds at `http://localhost:8000`
| `bash setup.sh` builds and starts everything from a fresh copy (no `code/laravel/`, no Docker volumes) and again on the running stack; stops with an error if a step fails; no absolute paths
| Code pushed to a GitHub repository (valid link)
| `README.md` has prerequisites, start, demo account, tests, stop and reset, and **Sources and Adaptations**
| Screenshot shows `docker compose ps` and an API response through nginx
- Docker files: `code/docker-compose.yml`, `code/docker/nginx/nginx.conf`, `code/docker/php/Dockerfile`, `code/docker/mysql/Dockerfile`, `code/env.example`
- Course example adapted for `setup.sh`: Module 2 `run1-5.sh` and Module 3 `run1-5-docker.sh` (structure only; my script builds my own API from `api-src/`)


## 4. Hugo and GitHub Actions
| Project 1 documents converted to Hugo pages: API tutorial (every endpoint with a request and a response) and Deployment (`setup.sh`, three containers, screenshot)
| Home, About, and Projects pages describe **my own work** (no sample names or links)
| Complete Hugo source and `.github/workflows/hugo.yml` are on GitHub; `hugo --minify` builds all pages without `-D`
| Site is published and the required pages are reachable (Actions run and site screenshots)
| A second content change appeared on the live site
- Page file names: `presentation/content/projects/api-tutorial.md`, `presentation/content/projects/docker-deployment.md`
- Course workflow adapted: Module 3 `3_Github_io/3_Github_io_Hugo_Deployment/workflows/hugo.yml`
