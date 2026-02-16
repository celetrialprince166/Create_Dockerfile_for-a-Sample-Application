# Dockerized Notes App (Next.js + NestJS + PostgreSQL)

## Project Title

Dockerized Notes App (Next.js + NestJS + PostgreSQL)

## Project Description (1-2 sentences)

A containerized, production-style **full-stack Notes application** built with **Next.js (frontend)**, **NestJS + TypeORM (backend API)**, and **PostgreSQL (database)**. The project demonstrates multi-stage Docker builds, non-root container hardening, health checks, and reliable service-to-service networking using Docker CLI flags.

## Table of Contents

- [Project Title](#project-title)
- [Project Description (1-2 sentences)](#project-description-1-2-sentences)
- [Motivation / Why This Project](#motivation--why-this-project)
- [Architecture Diagram](#architecture-diagram)
- [Prerequisites](#prerequisites)
- [Installation / Setup Instructions](#installation--setup-instructions)
- [Usage Examples](#usage-examples)
- [Project Structure](#project-structure)
- [Key Technologies](#key-technologies)
- [Learning Outcomes](#learning-outcomes)
- [Challenges & Solutions](#challenges--solutions)
- [Future Improvements](#future-improvements)
- [Contributing](#contributing)
- [License](#license)
- [Author & Contact](#author--contact)

## Motivation / Why This Project

This project was built to practice **practical DevOps fundamentals** in a realistic full-stack environment. Instead of running services manually, the goal was to package each component into a Docker image and run the entire stack with explicit, reproducible runtime configuration.

Key objectives:

- Build **lean, secure images** using multi-stage Dockerfiles and minimal base images (`node:20-alpine`)
- Configure services using Docker **flags** (`-p`, `-e`, `-v`, `--name`, `--network`, `--build-arg`)
- Ensure predictable startup behavior through **health checks** and backend DB retry logic
- Document the system clearly so another engineer (or employer) can reproduce the environment quickly

## Architecture Diagram

High-level architecture image:

![Dockerized Notes Application Architecture](./arch_img.png)

Text-only view:

```
┌───────────────────────────────┐
│            Browser            │
└───────────────┬───────────────┘
                │ http://localhost:3000
                v
┌───────────────────────────────┐
│   Next.js Frontend Container  │
│   - Serves UI on :3000        │
└───────────────┬───────────────┘
                │ http://localhost:3001/api
                v
┌───────────────────────────────┐
│   NestJS Backend Container    │
│   - API on :3001              │
│   - TypeORM → Postgres        │
└───────────────┬───────────────┘
                │ TCP 5432
                v
┌───────────────────────────────┐
│   PostgreSQL Container        │
│   - Persistent volume         │
│   - init.sql seed + schema    │
└───────────────────────────────┘
```

## Prerequisites

- **Docker Desktop / Docker Engine** (recommended: 24.x+)
- **Windows PowerShell** (commands below are PowerShell-friendly)
- Optional (for running without Docker):
  - **Node.js 20.x**
  - **npm 9+**

## Installation / Setup Instructions

> The steps below intentionally use Docker **flags** to make configuration explicit and reproducible.

### Option 1: Bootstrap script (recommended)

If you are using Bash (WSL, Git Bash, or macOS/Linux), you can bring the entire stack up or down with a single script.

```bash
cd docker_lab2
chmod +x ./bootstrap-app.sh

# Build images and start all services (PostgreSQL, backend, frontend)
./bootstrap-app.sh

# Start services using existing images (no rebuild)
./bootstrap-app.sh --no-build

# Tear everything down (containers + network)
./bootstrap-app.sh --destroy
```

The script will:
- Ensure the `notes-net` Docker network exists.
- Create a `notes-db-data` Docker volume.
- Start a `postgres:16-alpine` container named `notes-db` with `database/init.sql` mounted.
- Build `notes-backend` and `notes-frontend` images.
- Start containers `notes-backend` (port 3001) and `notes-frontend` (port 3000) with the correct `NEXT_PUBLIC_API_URL` baked in at build time.

### Option 2: Manual Docker commands

1. **Open the project folder**

   ```powershell
   cd docker_lab2
   ```

2. **Create a dedicated Docker network (recommended)**

   This enables container-to-container DNS resolution (e.g., backend reaches the DB as `notes-db`).

   ```powershell
   docker network create notes-net
   ```

3. **Start PostgreSQL (with init script + persistent volume)**

   ```powershell
   docker run -d `
     --name notes-db `
     --network notes-net `
     -e POSTGRES_USER=dbadmin `
     -e POSTGRES_PASSWORD=dbpassword `
     -e POSTGRES_DB=notesdb `
     -p 5432:5432 `
     -v notes-db-data:/var/lib/postgresql/data `
     -v "${PWD}\database\init.sql:/docker-entrypoint-initdb.d/init.sql:ro" `
     postgres:16-alpine
   ```

   **What the flags do:**

   - `-e ...`: sets DB credentials and the default database
   - `-p 5432:5432`: exposes Postgres locally (optional but useful for debugging)
   - `-v notes-db-data:...`: persists database data across restarts
   - `-v init.sql:...:ro`: initializes schema + sample notes on first run (read-only mount)
   - `--network notes-net`: makes the DB reachable by name from other containers

4. **Build the backend image (NestJS API)**

   ```powershell
   docker build -t notes-backend .\backend
   ```

5. **Run the backend container**

   The backend requires these environment variables at startup:
   `DB_HOST`, `DB_USERNAME`, `DB_PASSWORD`, `DB_NAME` (and optionally `DB_PORT`).

   ```powershell
   docker run -d `
     --name notes-backend `
     --network notes-net `
     -p 3001:3001 `
     -e NODE_ENV=production `
     -e PORT=3001 `
     -e DB_HOST=notes-db `
     -e DB_PORT=5432 `
     -e DB_USERNAME=dbadmin `
     -e DB_PASSWORD=dbpassword `
     -e DB_NAME=notesdb `
     notes-backend
   ```

6. **Build the frontend image (Next.js)**

   Important note: `NEXT_PUBLIC_*` variables are baked into the client bundle at build time, so the API URL must be passed during build.

   ```powershell
   docker build `
     --build-arg NEXT_PUBLIC_API_URL=http://localhost:3001/api `
     -t notes-frontend `
     .\frontend
   ```

7. **Run the frontend container**

   ```powershell
   docker run -d `
     --name notes-frontend `
     -p 3000:3000 `
     notes-frontend
   ```

8. **Verify everything is running**

   ```powershell
   docker ps
   ```

## Usage Examples

### Frontend (UI)

- Open `http://localhost:3000`

You should be able to create, edit, delete, search, and pin notes.

### Backend health check

```powershell
curl http://localhost:3001/health
```

### Notes API (REST)

Base URL: `http://localhost:3001/api`

#### List notes

```powershell
curl http://localhost:3001/api/notes
```

#### Create a note

```powershell
curl -X POST http://localhost:3001/api/notes `
  -H "Content-Type: application/json" `
  -d "{\"title\":\"Docker Notes\",\"content\":\"Hello from containers\",\"category\":\"Work\"}"
```

#### Update a note

```powershell
curl -X PUT http://localhost:3001/api/notes/1 `
  -H "Content-Type: application/json" `
  -d "{\"title\":\"Updated title\"}"
```

#### Pin/unpin a note

```powershell
curl -X PUT http://localhost:3001/api/notes/1/pin
```

#### Delete a note

```powershell
curl -X DELETE http://localhost:3001/api/notes/1
```

## Project Structure

```text
docker_lab2/
├── backend/                  # NestJS API (TypeScript)
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── package.json
│   ├── tsconfig.json
│   └── src/
├── frontend/                 # Next.js UI (TypeScript/React)
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── package.json
│   ├── next.config.js
│   ├── .env.local.example
│   └── app/
└── database/
    └── init.sql              # Postgres init script (schema + sample data)
```

## Key Technologies

- **Docker**: Packages each service into a consistent runtime and documents operational configuration via flags.
- **Next.js**: Frontend framework used to build a fast UI with production-ready build output (`standalone`).
- **NestJS**: Backend framework providing structure (controllers/services/modules) and clean API design.
- **TypeORM**: Maps entities to Postgres and manages schema synchronization during development.
- **PostgreSQL**: Reliable relational database for storing note data and supporting search/category filtering.

## Learning Outcomes

- ✓ Built and ran a multi-container application using Docker CLI flags
- ✓ Implemented multi-stage Docker builds to reduce production image size
- ✓ Applied least-privilege by running containers as **non-root** users
- ✓ Added container **health checks** for readiness validation
- ✓ Understood Next.js **build-time** environment constraints for `NEXT_PUBLIC_*` variables
- ✓ Practiced service networking using Docker networks and container DNS

## Challenges & Solutions

### Challenge 1: Next.js environment variables in containers

**Problem**: The frontend needs the API base URL available in the browser. Next.js bakes `NEXT_PUBLIC_*` variables into the client bundle at build time, so runtime env changes don’t affect the already-built JS.  
**Solution**: Build the frontend with `--build-arg NEXT_PUBLIC_API_URL=...` and wire that into the Docker build stage so the compiled client points to the correct API.  
**Learning**: Frontend containers often require build-time configuration, not only runtime environment variables.

### Challenge 2: Backend startup depends on database readiness

**Problem**: The backend may start before Postgres is ready, leading to connection failures.  
**Solution**: Use stable Docker networking (`notes-net` + `DB_HOST=notes-db`) and rely on configured retry attempts/delays on the DB connection.  
**Learning**: Real services need resilience around dependency startup timing.

### Challenge 3: Production hardening and image size

**Problem**: Shipping dev tooling and running as root increases risk and bloats images.  
**Solution**: Use multi-stage builds (deps/builder/production) and run the final containers as non-root users, keeping only runtime artifacts and dependencies.  
**Learning**: Small hardening steps improve security posture and reduce operational risk.

## Future Improvements

- [ ] Add `docker-compose.yml` for one-command startup while keeping Docker-CLI documentation
- [ ] Add CI to build images and run smoke tests (health checks + API checks)
- [ ] Add application observability (structured logs, metrics, dashboards)
- [ ] Add stricter CORS configuration for production environments

## Contributing

Contributions are welcome:

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a pull request

For large changes, open an issue first to discuss scope.

## License

This project is provided for learning purposes. Add a license file (e.g., MIT) if you plan to distribute it publicly.

## Author & Contact

**Prince Tetteh Ayiku**  
DevOps Engineer in Training

- GitHub: `https://github.com/celetrialprince166`
- LinkedIn: `https://www.linkedin.com/in/prince-ayiku-8943aa3a3/`
