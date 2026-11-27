# Dockerized Cloud API

A lightweight, containerized Python Flask REST API packaged with Docker (`python:3.12-slim`) for consistent local and cloud deployment.

## Overview

This project transitions a traditional Python web service into a self-contained Docker image. By packaging the application code (`app1.py`), Python runtime, and dependencies (`requirements.txt`) inside an isolated container image, the service runs identically across local development environments and cloud virtual machines without host-level dependency conflicts.

## Tech Stack

- **Language:** Python 3.12
- **Framework:** Flask
- **Containerization:** Docker (`python:3.12-slim` base image)
- **Default Port:** `5000`

## Project Structure

```text
dockerized-cloud-api/
├── app1.py             # Flask application with / and /health endpoints
├── Dockerfile          # Multi-step container build instructions
├── requirements.txt    # Python package dependencies
└── README.md           # Project documentation and usage guide
```

## API Endpoints

### `GET /`
Returns a welcome message confirming the containerized API is active and serving requests.

**Example Response (`200 OK`):**
```json
{
  "message": "Hello from my containerized cloud API!",
  "status": "success"
}
```

### `GET /health`
Provides a lightweight health-check endpoint for monitoring container availability and uptime.

**Example Response (`200 OK`):**
```json
{
  "status": "healthy"
}
```

## Getting Started

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed and running on your machine
- `curl` or a web browser for testing endpoints

### 1. Clone the Repository

```bash
git clone [https://github.com/AmanPandey-hub/dockerized-cloud-api.git](https://github.com/AmanPandey-hub/dockerized-cloud-api.git)
cd dockerized-cloud-api
```

### 2. Build the Docker Image

Build the image locally using the provided `Dockerfile`:

```bash
docker build -t cloud-api:v1 .
```

*(Note: Prefix Docker commands with `sudo` if your Linux user has not yet refreshed its `docker` group session).*

### 3. Run the Container

Launch the container in detached mode (`-d`) and map host port `5000` to container port `5000`:

```bash
docker run -d --name cloud-api-container -p 5000:5000 cloud-api:v1
```

### 4. Verify & Test Endpoints

Confirm the container is running:

```bash
docker ps
```

Send test requests to both routes:

```bash
curl [http://127.0.0.1:5000/](http://127.0.0.1:5000/)
curl [http://127.0.0.1:5000/health](http://127.0.0.1:5000/health)
```

## Useful Container Management Commands

- **View live container logs:**
  ```bash
  docker logs cloud-api-container
  ```
- **Stop the running container:**
  ```bash
  docker stop cloud-api-container
  ```
- **Restart a stopped container:**
  ```bash
  docker start cloud-api-container
  ```
- **Remove the container:**
  ```bash
  docker rm -f cloud-api-container
  ```

## Key Implementation Details

- **Host Binding (`0.0.0.0`):** `app1.py` binds Flask to `0.0.0.0` on port `5000` so incoming traffic forwarded through Docker's network bridge reaches the application inside the container.
- **Layer Caching:** `Dockerfile` copies and installs `requirements.txt` prior to copying `app1.py`, allowing Docker to reuse the dependency layer during code-only updates.
- **Minimal Footprint:** Built on `python:3.12-slim` with `pip install --no-cache-dir` to minimize image size.
