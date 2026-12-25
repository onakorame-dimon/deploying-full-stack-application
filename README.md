# Full-Stack Application Deployment

A cloud-hosted full-stack application demonstrating Docker containerization and centralized observability.

Part of the [DevOps Dojo CV Challenge](https://github.com/The-DevOps-Dojo/cv-challenge01). See the [project requirements](docs/REQUIREMENTS.md) for the challenge requirements.


## Project Overview

The deployment consists of two Docker Compose stacks connected through a shared Docker network.

The application stack runs the React frontend, FastAPI backend, PostgreSQL database, Adminer, and Nginx Proxy Manager. The separate observability stack collects application and container metrics using Prometheus and cAdvisor, while Grafana Alloy forwards container logs to Loki for centralized aggregation.

Grafana brings these telemetry sources together, providing dashboards for monitoring application activity, container performance, and logs.

The deployment includes:

- React frontend and FastAPI backend.
- PostgreSQL database and Adminer.
- Nginx Proxy Manager for reverse proxying and HTTPS.
- Prometheus, Grafana Alloy, Loki, and Grafana for monitoring and logs.

## Architecture

```mermaid
flowchart TB
    User[Users] --> DNS[Domain / DNS]
    DNS --> NPM[Nginx Proxy Manager]

    subgraph APP[Application stack]
        NPM --> Frontend[React frontend]
        NPM --> API[FastAPI backend]
        NPM --> Adminer[Adminer]
        API --> DB[(PostgreSQL)]
    end

    subgraph OBS[Monitoring stack]
        Alloy[Grafana Alloy] --> Prometheus[Prometheus]
        Alloy --> Loki[Loki]
        Grafana[Grafana] --> Prometheus
        Grafana --> Loki
    end

    NPM -. "shared-network" .- Grafana
```

The application and monitoring services run in separate Docker Compose projects and communicate over the external `shared-network`. Nginx Proxy Manager provides the public entry point to the application and selected monitoring interfaces.

## Technology stack

| Component | Technology |
|---|---|
| Frontend | React, Nginx |
| Backend | FastAPI |
| Database | PostgreSQL |
| Database UI | Adminer |
| Containers | Docker |
| Orchestration | Docker Compose |
| Reverse proxy | Nginx Proxy Manager |
| Monitoring and logs | Prometheus, Grafana Alloy, Loki, Grafana |
| Hosting | AWS EC2 |


## Getting started

### Prerequisites

- Git
- Docker 
- Docker Compose

## Steps to run locally

verify all required programms are installed

```bash 
git --version
docker --version
docker compose version
```


### 1. Clone the repository

```bash
git clone https://github.com/onakorame-dimon/deploying-full-stack-application.git
cd deploying-full-stack-application
```

### 2. Configure environment variables

Create `frontend/.env` and `backend/.env` with the values required by the application. Keep credentials and other secrets out of version control.
Required variables can be found in `frontend/.env.example` and `backend/.env.example`

**IMPORTANT:** The `.env` file should **NOT** be commited to git!

#### Required configuration variables


| Variable | Purpose | Example |
|---|---|---|
| `SECRET_KEY` | Secret key used for application security and token signing. | `changethis123` |
| `FIRST_SUPERUSER` | Email address of the initial administrator account. | `challenge@devopsdojo.com` |
| `FIRST_SUPERUSER_PASSWORD` | Password for the initial administrator account. | `devopsdojo57` |
| `POSTGRES_SERVER` | Hostname of the PostgreSQL database service. | `db` |
| `POSTGRES_PORT` | Port on which PostgreSQL listens. | `5432` |
| `POSTGRES_DB` | Name of the application database. | `app` |
| `POSTGRES_USER` | PostgreSQL username used by the application. | `app` |
| `POSTGRES_PASSWORD` | Password for the PostgreSQL user. | `changethis123` |
| `VITE_API_URL` | Base URL used by the frontend to communicate with the backend API. | `https://your-domain` |

**Note:** The credentials shown are examples. Replace the secret key, administrator password, and database password with strong, unique values before deploying to production. Set `VITE_API_URL` to the publicly accessible backend API URL expected by the frontend.

### 3. Create the shared network

```bash
docker network create shared-network
```

### 4. Build the application images

```bash
docker build -t frontend:latest ./frontend
docker build -t backend:latest ./backend
```

### 6. Start the application

```bash
docker compose  up -d
```

### 7. Start the monitoring stack

```bash
docker compose -f mon-docker-compose.yaml up -d
```

### 8. Configure Nginx Proxy Manager

From your browser, open the url: `localhost:81` to configure the proxy manager via the webUI.

![Image](./docs/img/npm_config.png)

### 7. Verify the application is running

![image](./docs/img/verify_app.png)

**NOTE:** I configured a host file entry (on Windows O.S) that points the domain jerrylabs.com to the localhost IP address 127.0.0.1 

### 8. Clean Up

Stop all the running instances

```bash
docker compose down
docker compose -f mon-docker-compose.yaml up down
```

## Additional Documentation

- [Challenges and project reflections](docs)
- [Medium article]() on how I accomplished the project
