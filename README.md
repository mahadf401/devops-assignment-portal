# Assignment Submission Portal (CSC418 DevOps Lab Final)

Containerised Flask web application with automated CI/CD using Jenkins, Docker, Docker Compose, and Docker Hub.

- **Student:** Mahad Farooq (`FA23-BSE-036`)
- **GitHub Repository:** https://github.com/mahadf401/devops-assignment-portal
- **Docker Hub Repository:** https://hub.docker.com/r/mahadf401/devops-assignment-portal
- **Portal URL (local):** http://localhost:5000

## Configuration (Environment Variables)
- `DATA_DIR` (default: `/data`) — directory where `submissions.json` is stored
- `PORT` (default: `5000`) — port Flask listens on (`0.0.0.0`)
- `PORTAL_IMAGE` (default: `submission-portal:latest`) — image tag deployed by Docker Compose

## Method 1: Dockerfile

Build the image:
```bash
docker build -t submission-portal:v1 .
```

Run automated tests inside the built image:
```bash
docker run --rm submission-portal:v1 pytest -v
```

Start the portal with a named volume for persistence:
```bash
docker run -d --name portal-test -p 5000:5000 -v portal_data:/data submission-portal:v1
```

Verify persistence across container replacement:
```bash
docker rm -f portal-test
docker run -d --name portal-test-2 -p 5000:5000 -v portal_data:/data submission-portal:v1
```

Inspect the named volume:
```bash
docker volume ls
docker volume inspect portal_data
```

## Method 2: Docker Compose

Build and start the portal in the background:
```bash
docker compose up -d --build
```

Check container and health status:
```bash
docker compose ps
```

Run automated tests through the Compose test service:
```bash
docker compose run --rm tests
```

Stop and remove containers/network (keeps saved submissions in the named volume):
```bash
docker compose down
```

Recreate the portal using the existing named volume:
```bash
docker compose up -d
```

Inspect the Compose-managed named volume:
```bash
docker volume ls
docker volume inspect devops-assignment-portal_portal_data
```

> **Note on `docker compose down -v`:** Running `docker compose down` preserves the named volume (`devops-assignment-portal_portal_data`) and all saved submissions. Adding `-v` deletes the volume as well and permanently wipes stored data.

## Health Check & CI/CD
- **Health endpoint:** `GET http://localhost:5000/health` returns HTTP `200` (`{"status":"healthy"}`).
- **Pipeline:** Jenkins (`Jenkinsfile`) reads from `main` via GitHub SCM, builds and tags the image with the Git commit SHA and `latest`, runs automated tests inside containers (publishing JUnit results), pushes passing images to Docker Hub using stored Jenkins credentials (`dockerhub-creds`), deploys via Docker Compose, and verifies `/health`.
