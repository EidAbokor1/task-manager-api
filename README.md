# Task Management API

I'm building this to get more comfortable writing Python and understanding what happens behind an API request. It started with a list of dictionaries and now stores tasks in PostgreSQL.

You can create, list, find, complete and delete tasks. It has input validation, error responses, Alembic migrations and eight passing tests using a separate test database.

Built with Python, FastAPI, Pydantic, SQLAlchemy and Psycopg. The API and PostgreSQL now run together with Docker Compose.

## How it fits together

`api.py` handles HTTP requests, `task_manager.py` contains the task operations, `models.py` maps tasks to database rows, and `database.py` sets up the engine.

Earlier learning scripts live in `practice/`. Run them from the project root as modules, for example `python -m practice.class_practice`. The database exercises change records when run. Start the API with `api:app`.

## Run with Docker Compose

You'll need Docker with Compose. Run these commands from the project folder. If you used the earlier setup, stop the standalone database with `docker stop task-manager-db` and stop any local Uvicorn process before starting Compose. They use the same ports.

Set a local database password. In zsh, this prompts without displaying it:

```zsh
read -rs 'TASK_DB_PASSWORD?Database password: '
export TASK_DB_PASSWORD
```

Use the original password if you're reusing an existing database volume. For a new volume, choose a local development password.

```bash
docker volume create task_manager_pgdata
docker compose up --build -d --wait
docker compose exec api python -m alembic upgrade head
```

The volume command creates storage if it doesn't exist and keeps it if it does. Compose reuses that external volume, waits for PostgreSQL's health check, and starts the API. Run the migration command to bring a fresh or already migration-managed database up to date.

Check the services and try a request:

```bash
docker compose ps
curl -i http://127.0.0.1:8000/tasks
```

Open [localhost:8000/docs](http://127.0.0.1:8000/docs) to try the endpoints.

The API reaches PostgreSQL at `db:5432` on the Compose network. From your Mac, the API is at `127.0.0.1:8000` and PostgreSQL is at `127.0.0.1:5432`. The database volume is mounted at `/var/lib/postgresql` for PostgreSQL 18.

Stop the setup with `docker compose down`. The external volume stays in place, so the tasks remain when you start it again. Deleting the volume removes the database data. Keep `TASK_DB_PASSWORD` exported in the terminal where you run Compose.

To rebuild after changing Python code, run `docker compose up --build -d`. The Dockerfile installs packages before copying the source so unchanged dependencies can use the build cache. `.dockerignore` excludes the local virtual environment, Git history, local `.env` files and caches.

## Python development

For local development and tests, you'll need Python. I built and tested this with Python 3.14.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
```

To run the API locally with automatic reload while keeping PostgreSQL in Compose:

```bash
docker compose stop api
python -m uvicorn api:app --reload
```

Keep the database running and `TASK_DB_PASSWORD` exported. `database.py` reads `TASK_DB_HOST` (default `127.0.0.1`) and `TASK_DB_NAME` (default `task_manager`). Compose sets the host to `db` inside the API container. The database user is `task_user` and the port is `5432`.

## Endpoints

```text
GET    /tasks
GET    /tasks/{task_id}
POST   /tasks
PATCH  /tasks/{task_id}/complete
DELETE /tasks/{task_id}
```

Example request:

```bash
curl -i -X POST http://127.0.0.1:8000/tasks \
  -H 'Content-Type: application/json' \
  -d '{"title": "Learn backend engineering"}'
```

Creation returns `201`. Empty titles return `400`, a missing title returns `422`, and missing tasks return `404`.

## Tests

With the Compose database running, activate your virtual environment and install the development requirements above. Create the test database once, then migrate it and run the suite from your Mac:

```bash
docker compose exec db createdb -U task_user task_manager_test
TASK_DB_NAME=task_manager_test python -m alembic upgrade head
TASK_DB_NAME=task_manager_test python -m pytest tests -v
```

PostgreSQL needs to be running; Uvicorn doesn't. The tests check validation, CRUD and missing-task responses. A guard requires the test database name, and the cleanup fixture deletes its task rows before and after each database test.

All eight tests passed in the latest test run, with one Starlette/AnyIO deprecation warning. I also created a task through the API running in Docker, replaced the API container, and retrieved the same task successfully. Dependencies are listed in `requirements.txt` and `requirements-dev.txt`; direct versions are pinned, transitive versions aren't locked.

Next: user registration, login and task ownership.
