---
title: Local Development
intro: How to set up the project for local development.
versions:
    abr: "<=1.9.0"
---

**NOTE**: If you use VSCode or Zed, you can also open up the project with the given dev container settings and then follow the instructions below to get everything set up correctly.

Alternatively, you can also use [mise](https://mise.jdx.dev/) to get the correct tools locally.

Project uses Python virtual environments which help isolate any installed packages to this directory. Project was made with `Python 3.12` and uses new generics introduced in 3.12. Older python versions might not work or could have incorrect typing.

For improved dependency management, `uv` is used instead of `pip`.

```sh
# This creates the venv as well as installs all dependencies
uv sync
```

For local development, environment variables can be added to `.env.local` (or `.env` which is in the gitignore).

## Initialize Database

[Alembic](https://alembic.sqlalchemy.org/en/latest/) is used to create database migrations. Run the following before starting up the application for the first time. It will initialize the directory if non-existant, create the database file as well as execute any required migrations.

```sh
just alembic_upgrade # or simply 'just au'
# or if you don't have 'just':
uv run alembic upgrade heads
```

_In case of any model changes, remember to create migrations using `alembic revision --autogenerate -m "<message>"`. Note that alembic ALTER table migrations leave out unique constraints for postgres, so those have to be added manually._

## Running

Running the application is best done in multiple terminals:

1. Start FastAPI dev mode:

```sh
just dev # or simply 'just d'
# or if you don't have 'just':
uv run fastapi dev
```

Website can be visited at http://localhost:8000.

2. Tailwind is used in combination with [DaisyUI](https://daisyui.com). Download the source files using the following commands:

```sh
just install_daisy
# or manually
curl -sLo static/daisyui.mjs https://github.com/saadeghi/daisyui/releases/latest/download/daisyui.mjs
curl -sLo static/daisyui-theme.mjs https://github.com/saadeghi/daisyui/releases/latest/download/daisyui-theme.mjs
```

3. Start Tailwindcss watcher. Required for any CSS styling.

```sh
just tailwind # or simply 'just tw'

tailwindcss -i static/tw.css -o static/globals.css --watch
# Alternatively npx can be used to run tailwindcss
npx @tailwindcss/cli@4 -i static/tw.css -o static/globals.css --watch
```

## Docker Compose

The docker compose can also be used to run the app locally:

```bash
docker compose --profile local up --build
```
