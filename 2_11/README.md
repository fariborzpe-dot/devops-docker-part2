# 2.11 My dev environment (DRAFT, Fariborz: review and rewrite in your own words)

I use containers for the todo backend that I built in the DevOps with Kubernetes course.
Before, I needed a local Postgres installation to run it. Now `docker-compose.yaml` in this
folder starts both the backend and a Postgres database with one command:

    docker compose up --build

- The backend is built from `todo-backend/Dockerfile` and listens on http://localhost:3000/todos.
- Postgres runs in its own container; the backend reaches it by the service name `db`.
- The database is kept in a named volume, so my test todos survive `docker compose down`.
  `docker compose down -v` gives me a clean database.
- Test: `curl -X POST -d '{"text":"test"}' localhost:3000/todos` and then `curl localhost:3000/todos`.
