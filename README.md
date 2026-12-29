# Docker Cloud Project

**Student:** Mrwan  
**Project:** Docker Cloud Project (Task 5 — Deploy a Website on Render Using Docker)

A simple, responsive static website built with HTML and CSS, served by Nginx inside a lightweight Docker container, and deployed on Render as a Docker Web Service (not a Static Site).

## Repository

https://github.com/mrwan-pentest/render-docker-project

## Project Structure

| File | Purpose |
| --- | --- |
| `index.html` | Main homepage (Docker-based cloud hosting overview, containers explanation, project info, student name, deployment status) |
| `style.css` | Modern, responsive styling for desktop and mobile |
| `Dockerfile` | Builds the container image from `nginx:alpine` and copies the site files |
| `default.conf.template` | Nginx server template rendered at container startup using the `PORT` environment variable |
| `.dockerignore` | Excludes non-runtime files from the Docker build context |

## How Docker Support Works Here

- **Base image:** official `nginx:alpine` (small, lightweight, includes `envsubst` via the official Nginx entrypoint scripts).
- **Dynamic port for Render:** `default.conf.template` is placed in `/etc/nginx/templates/`. On container startup, the official Nginx entrypoint (`20-envsubst-on-templates.sh`) renders it to `/etc/nginx/conf.d/default.conf`, replacing `${PORT}` with Render's runtime `PORT` value.
- **Default port:** `ENV PORT=10000` sets Render's default expected port (10000) when no override is provided.
- **Foreground process:** `CMD ["nginx", "-g", "daemon off;"]` keeps Nginx in the foreground so the container starts automatically and stays running.

## Local Docker Commands

Run these on a machine with Docker installed:

```bash
# Build the image
docker build -t cloud-hosting-docker .

# Run on default port 10000
docker run --rm -p 10000:10000 -e PORT=10000 cloud-hosting-docker

# Or test a custom dynamic port (e.g. port 8080)
docker run --rm -p 8080:8080 -e PORT=8080 cloud-hosting-docker
```

Then open `http://localhost:10000` (or `http://localhost:8080`) in a browser.

## Render Deployment

- **Method:** New **Web Service** from GitHub repository `mrwan-pentest/render-docker-project`, branch `main`.
- **Runtime:** **Docker** (Render detects `Dockerfile` in the repository root automatically).
- **Plan:** Free instance type.

### Local Test Environment Note

Docker is not installed in the development VM used to prepare this repository, and installing system packages requires administrator privileges. Local Docker image build/execution was therefore not performed inside this VM; Nginx configuration and HTTP serving were validated locally with Nginx, and the full Docker image build and container execution take place on Render's remote Docker builders (verified via Render deploy logs and the live URL).
