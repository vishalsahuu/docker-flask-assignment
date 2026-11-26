
# Docker Flask Assignment

## Project Description
A simple Flask application containerized using Docker.

## Technologies Used
- Python 3.12
- Flask
- Docker
- GitHub Actions

## Application Endpoints

| Endpoint | Description |
|---|---|
| `/` | Returns Hello from DevOps! |
| `/health` | Returns application health status |

## Run Locally

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python app.py
```

## Build Docker Image

```bash
sudo docker build -t myapp .
```

## Run Docker Container

```bash
sudo docker run -d -p 5000:5000 --name myapp-container myapp
```

## Test Application

Home endpoint:

```bash
curl http://localhost:5000/
```

Output:

```text
Hello from DevOps!
```

Health endpoint:

```bash
curl http://localhost:5000/health
```

Output:

```json
{"status":"ok"}
```

## GitHub Actions CI

A GitHub Actions workflow is configured at `.github/workflows/build.yml`.

It automatically builds the Docker image on every push to the repository.

## Dockerfile Bug Fixes

The following bugs were identified and corrected:

1. `FORM` was replaced with `FROM`.
2. `requirement.txt` was replaced with `requirements.txt`.
3. Port mapping `5000:8080` was corrected to `5000:5000`.
