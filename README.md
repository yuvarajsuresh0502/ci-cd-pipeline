# DevOps CI/CD Pipeline

A beginner-friendly DevOps project demonstrating a Dockerized web application and an automated CI pipeline using GitHub Actions.

## Architecture

Developer
-> GitHub
-> GitHub Actions
-> Docker Build
-> Container Test
-> Application Test

## Technologies

- Git
- GitHub
- GitHub Actions
- Docker
- Docker Compose
- Nginx
- HTML/CSS

## Project Structure

```text
devops-cicd-pipeline/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── app/
│   ├── index.html
│   └── style.css
├── nginx/
│   └── default.conf
├── Dockerfile
├── docker-compose.yml
├── .gitignore
└── README.md
```

## Run Locally

Make sure Docker Desktop is installed and running.

```bash
docker compose up -d --build
```

Open:

```text
http://localhost
```

Stop the application:

```bash
docker compose down
```

## CI Pipeline

The GitHub Actions workflow runs when code is pushed to `main` or a pull request targets `main`.

It performs:

1. Checkout source code
2. Build Docker image
3. Start a test container
4. Test the application with curl
5. Stop the test container

## Future Improvements

- Push Docker image to Docker Hub
- Deploy automatically to AWS EC2
- Add environment variables and secrets
- Add application health checks
- Add monitoring with Prometheus and Grafana
