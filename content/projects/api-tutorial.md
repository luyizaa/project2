---
title: "Student and Course API Tutorial"
date: 2026-12-11
description: "How to use the Laravel REST API: endpoints, authentication, and examples"
draft: false
---

This API manages students and courses with Laravel and MySQL. It has 10 resource endpoints:
5 for `/api/students` and 5 for `/api/courses`. The `POST`, `PUT`, and `DELETE` endpoints require a Bearer token.
It started as a PHP API in Project 1 and now runs in Docker (see the
[deployment guide](../docker-deployment/)).


## Changes from Project 1
| Project 1 (PHP) | Project 2 (Laravel) |
|---|---|
| `http://localhost:8080/students` | `http://localhost:8000/api/students` |
| One fixed token checked in PHP | Token from `POST /api/login` (Sanctum), deleted by `POST /api/logout` |
| Plain PHP and SQL | Routes, controllers, and Eloquent models |
| Tables from `schema.sql` | Tables from migrations, data from seeders |
| Bad input returns `400` | Bad input returns `422` with an `errors` object |
| Unknown or non-numeric ID handled in PHP | Unknown or non-numeric ID returns `404` (route model binding) |
| Create, update, and delete were public | Create, update, and delete need a Bearer token |
| | Every response uses `{"success", "message", "data"}` |


## Endpoints
| # | Method | Endpoint | Auth |
|---|---|---|---|
| 1 | GET | `/api/students` | none |
| 2 | GET | `/api/students/{id}` | none |
| 3 | POST | `/api/students` | Bearer token |
| 4 | PUT | `/api/students/{id}` | Bearer token |
| 5 | DELETE | `/api/students/{id}` | Bearer token |
| 6 | GET | `/api/courses` | none |
| 7 | GET | `/api/courses/{id}` | none |
| 8 | POST | `/api/courses` | Bearer token |
| 9 | PUT | `/api/courses/{id}` | Bearer token |
| 10 | DELETE | `/api/courses/{id}` | Bearer token |

Extra (not counted): `POST /api/login`, `POST /api/logout`, and `GET /api/me`.


## Database
Table `students`: id, name, email, age, major, year.
Table `courses`: id, title, department, credits.
The tables are created by migrations and filled by seeders (2 students, 2 courses, 2 demo users).

## Authentication
Log in with a demo account to receive a token:

```bash
curl -X POST http://localhost:8000/api/login \
  -H "Accept: application/json" -H "Content-Type: application/json" \
  -d '{"email":"student@university.edu","password":"student123"}'
```

Response:

```json
{"message":"Login successful","token":"1|abc123...","token_type":"Bearer","expires_in":3600,"user":"Student"}
```

Save the token and send it in the `Authorization` header on protected endpoints:

```bash
TOKEN="1|abc123..."
```

A wrong password returns `401`:

```json
{"message":"Invalid email or password"}
```

A missing or invalid token on a protected endpoint returns `401`:

```json
{"message":"Unauthenticated."}
```

## GET /api/students
```bash
curl -H "Accept: application/json" http://localhost:8000/api/students
```

```json
{"success":true,"message":"Students retrieved successfully","data":[{"id":1,"name":"John Example","email":"johnexample@nku.edu","age":null,"major":"Cybersecurity","year":1},{"id":2,"name":"Jane Example","email":"janeexample@nku.edu","age":null,"major":"Cybersecurity","year":4}],"total":2}
```

## GET /api/students/{id}

```bash
curl -H "Accept: application/json" http://localhost:8000/api/students/1
```

```json
{"success":true,"message":"Student retrieved successfully","data":{"id":1,"name":"John Example","email":"johnexample@nku.edu","age":null,"major":"Cybersecurity","year":1}}
```

An unknown ID returns `404`:

```json
{"message":"No query results for model [App\\Models\\Student] 999"}
```

## POST /api/students (protected)

```bash
curl -X POST http://localhost:8000/api/students \
  -H "Accept: application/json" -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"name":"Grace Lee","email":"grace.lee@university.edu","major":"Computer Science","year":2}'
```

Response (`201`):

```json
{"success":true,"message":"Student created successfully","data":{"name":"Grace Lee","email":"grace.lee@university.edu","major":"Computer Science","year":2,"id":3}}
```

Invalid input (for example a bad email) returns `422` with the validation errors:

```json
{"message":"The email field must be a valid email address.","errors":{"email":["The email field must be a valid email address."]}}
```


## PUT /api/students/{id} (protected)

Send only the fields to change.

```bash
curl -X PUT http://localhost:8000/api/students/3 \
  -H "Accept: application/json" -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"major":"Mathematics"}'
```

```json
{"success":true,"message":"Student updated successfully","data":{"id":3,"name":"Grace Lee","email":"grace.lee@university.edu","age":null,"major":"Mathematics","year":2}}
```

## DELETE /api/students/{id} (protected)

```bash
curl -X DELETE http://localhost:8000/api/students/3 \
  -H "Accept: application/json" -H "Authorization: Bearer $TOKEN"
```

```json
{"success":true,"message":"Student deleted successfully"}
```

Without a valid token the server returns `401` and the student is not deleted.

## GET /api/courses

```bash
curl -H "Accept: application/json" http://localhost:8000/api/courses
```

```json
{"success":true,"message":"Courses retrieved successfully","data":[{"id":1,"title":"Example Course","department":"Cybersecurity","credits":3},{"id":2,"title":"Another Example","department":"Computer Science","credits":2}],"total":2}
```

## GET /api/courses/{id}

```bash
curl -H "Accept: application/json" http://localhost:8000/api/courses/1
```

```json
{"success":true,"message":"Course retrieved successfully","data":{"id":1,"title":"Example Course","department":"Cybersecurity","credits":3}}
```

An unknown ID returns `404`:

```json
{"message":"No query results for model [App\\Models\\Course] 999"}
```

## POST /api/courses (protected)

```bash
curl -X POST http://localhost:8000/api/courses \
  -H "Accept: application/json" -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"title":"Cloud Computing","department":"Computer Science","credits":3}'
```

Response (`201`):

```json
{"success":true,"message":"Course created successfully","data":{"title":"Cloud Computing","department":"Computer Science","credits":3,"id":3}}
```

A missing `title` returns `422`:

```json
{"message":"The title field is required.","errors":{"title":["The title field is required."]}}
```

## PUT /api/courses/{id} (protected)

```bash
curl -X PUT http://localhost:8000/api/courses/3 \
  -H "Accept: application/json" -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"credits":4}'
```

```json
{"success":true,"message":"Course updated successfully","data":{"id":3,"title":"Cloud Computing","department":"Computer Science","credits":4}}
```

## DELETE /api/courses/{id} (protected)

```bash
curl -X DELETE http://localhost:8000/api/courses/3 \
  -H "Accept: application/json" -H "Authorization: Bearer $TOKEN"
```

```json
{"success":true,"message":"Course deleted successfully"}
```

## Logout

```bash
curl -X POST http://localhost:8000/api/logout \
  -H "Accept: application/json" -H "Authorization: Bearer $TOKEN"
```

```json
{"message":"Logged out"}
```


## Testing

- `code/test_curl.sh`: command line tests for all endpoints
- `http://localhost:8000/test_client.html`: browser test client for all endpoints