[![ci](https://github.com/MochitoMacchiato/incident-tracker/actions/workflows/ci.yml/badge.svg)](https://github.com/MochitoMacchiato/incident-tracker/actions/workflows/ci.yml)

# Incident Tracker

FastAPI + PostgreSQL incident API.

## Architecture

```mermaid
flowchart LR
  Dev["Developer"] -->|git push| GH["GitHub"]
  GH --> CI["GitHub Actions: lint and test"]
  CI -->|"OIDC role: build and push"| ECR["Amazon ECR"]
  subgraph EC2["EC2 instance"]
    API["api container :8000"] --> DB[("db container: Postgres")]
  end
  ECR -.->|"manual pull with instance role"| API
  Me["My laptop, my IP only"] -->|"HTTP :8080"| API
```

On every merge to `main`, the pipeline tests the code, builds a Docker image, tags it with the commit SHA and pushes it to ECR. Deploying to EC2 is a manual step.

## Run locally
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```
Docs page: http://127.0.0.1:8000/docs

![API docs](docs/api-docs.png)

## Running tests

The tests use a separate PostgreSQL database so your real data is never touched.

### One-time setup

1. Create the test database (the name must end in `_test`):

   ```bash
   sudo -u postgres psql -c "CREATE DATABASE incident_tracker_test OWNER incident_app;"
   ```

2. Create and activate a virtual environment, then install dependencies:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

### Each new terminal

```bash
source .venv/bin/activate
export TEST_DATABASE_URL="postgresql+psycopg2://incident_app:<your-password>@localhost:5432/incident_tracker_test"
```

Replace `<your-password>` with your own. Never commit it.

### Run

From the repository root:

```bash
python -m pytest tests/ -v
```

### Notes

- Each test starts with fresh, empty tables. The fixture in `tests/conftest.py` drops and recreates them, then inserts one service (`id 1`).
- `conftest.py` refuses to run if the database name does not end in `_test`.
- Run pytest from the repo root. Running it from inside `tests/` causes `ModuleNotFoundError: No module named 'app'`.


## Image sizes

All sizes were measured with `docker images` on the same machine. The base image is `python:3.14-slim` in every row.

| Image | Disk usage | Content size (compressed) |
|---|---|---|
| `incident-tracker:single` (single-stage, `pip --no-cache-dir`) | 361 MB | 84.8 MB |
| `incident-tracker:multi` (multi-stage, `pip --no-cache-dir`) | 346 MB | 81.1 MB |
| *Experiment:* single-stage **without** `--no-cache-dir` | 427 MB | 116 MB |

**What this shows**
- Multi-stage vs single-stage with `--no-cache-dir`: 15 MB smaller on disk (about 4%). The saving is small because pip's cache was already disabled and the dependencies need no compilers.
- Multi-stage vs single-stage without `--no-cache-dir`: 81 MB smaller on disk (about 19%) and 34.9 MB smaller compressed (about 30%). The pip cache stays in a single-stage image, but it is left behind in the discarded build stage of a multi-stage one.
- Takeaway: multi-stage keeps build leftovers out of the shipped image without needing to remember each cleanup flag.

*Disk usage is the uncompressed size of all layers. Content size is the compressed size, roughly what a registry transfers.*
*Verified in ECR (`ap-southeast-2`): the pushed `incident-tracker:multi` image is 81,133,364 bytes (81.1 MB), matching the content size above.*

## CI

A GitHub Actions workflow (`.github/workflows/ci.yml`) runs on every pull request and every push to `main`:

1. Check out the code and set up Python 3.14 with pip caching
2. Install dependencies
3. Lint with ruff
4. Run pytest with coverage against a Postgres 16 service container
5. On a push to `main` (not on pull requests), and only after the tests pass, a second job, `build-and-push`, builds the Docker image, tags it with the full commit SHA and pushes it to Amazon ECR. It authenticates through a GitHub OIDC role, so no AWS keys are stored in the repo or in GitHub secrets.

| Metric | Value |
|---|---|
| Tests | 15 passed |
| Coverage | 96% (104 statements, 4 missed) |
| Test job run time | 31s |
| Build-and-push job run time | 33s |
| Full pipeline run time (merge to main) | 1m 9s |

The 4 uncovered lines are `get_db()` in `app/database.py`. The tests replace it with a test-database override in `tests/conftest.py`, so the real function never runs.

*Measured from the GitHub Actions run summary of one merge to main (no re-runs) and the pytest-cov report.*

## Deploy to EC2

**Setup (once):** an Amazon Linux 2023 instance in `ap-southeast-2` with an IAM role that can read ECR (no access keys on the server). Its security group allows SSH (22) and the app port (8080) from my IP only.

**Run:**

```bash
git clone https://github.com/MochitoMacchiato/incident-tracker.git && cd incident-tracker
cp .env.example .env        # then set a real password and ECR_IMAGE=<registry>/incident-tracker:<commit-sha>
aws ecr get-login-password --region ap-southeast-2 | docker login --username AWS --password-stdin <registry>
docker compose -f docker-compose.server.yaml up -d
curl localhost:8080/health   # {"status":"ok"}
```

**From `git push` to a running container:**
1. Push to `main`.
2. GitHub Actions lints and runs the tests against a Postgres service container.
3. If they pass, the build job assumes an AWS role through OIDC (no stored keys).
4. It builds the image and pushes it to ECR, tagged with the commit SHA.
5. On EC2, the instance role gets an ECR login token and pulls that tag.
6. Docker Compose starts Postgres, waits for its healthcheck, then starts the API.

![App answering on EC2](docs/ec2-running.png)

## Measured numbers

| Metric | Value | How measured |
|---|---|---|
| Tests | 15 passed | pytest |
| Coverage | 96% | pytest --cov |
| Full pipeline run time | 1m 9s | GitHub Actions run summary |
| Image size (multi-stage) | 81.1 MB compressed | docker images, confirmed in ECR |
| Endpoints | 6 | /docs page |

## Known limits

- **Data lives on one disk.** Postgres is a container on the same instance, with its data in a Docker volume and no backups. Terminating the instance loses the data. A managed database (RDS) would fix this.
- **Deploys are manual.** The pipeline pushes to ECR, but updating the server means SSH, editing the image tag in `.env` and running Compose.
- **No HTTPS.** Traffic uses plain HTTP, restricted to one IP by the security group.
- **No authentication on the API.** Anyone who can reach the port can read and change incidents.
- **Broad EC2 permissions.** The daily IAM user's group has `AmazonEC2FullAccess`, which is wider than least privilege.
- **Public IP changes** on every stop and start, and the security group is tied to my current home IP.