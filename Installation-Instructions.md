### Prerequisites

- Docker 20.10 or higher
- Docker Compose v2
- Git

### Quick Start (Demo Environment)

Clone the repository and run the demo setup:

```bash
git clone https://github.com/yusufizzetmurat/SWE-573.git
cd SWE-573
make demo
```

This command will:
1. Build Docker containers for all services (PostgreSQL, Redis, Django backend, React frontend)
2. Start all services
3. Run database migrations
4. Create demo user accounts and sample services

The process takes approximately 2-3 minutes on first run.

Once complete, access the application at: **http://localhost:5173**

### Demo Accounts

All demo accounts use password: `demo123`

| Email | Name | TimeBank Balance |
|-------|------|------------------|
| elif@demo.com | Elif Yılmaz | 5 hours |
| marcus@demo.com | Marcus Weber | 3 hours |
| cem@demo.com | Cem Demir | 2 hours |
| ayse@demo.com | Ayşe Kaya | 4 hours |

### Alternative: Manual Docker Compose Setup

If you prefer not to use Make commands:

```bash
# Clone repository
git clone https://github.com/yusufizzetmurat/SWE-573.git
cd SWE-573

# Build containers
docker compose build

# Start all services
docker compose up -d

# Run migrations
docker compose exec backend python manage.py migrate

# Create demo data
docker compose exec backend bash -c "cd /code && DJANGO_SETTINGS_MODULE=hive_project.settings python setup_demo.py"

# View logs
docker compose logs -f
```

### Useful Commands

| Command | Description |
|---------|-------------|
| `make demo` | Full setup with demo data |
| `make build` | Build containers without demo data |
| `make logs` | View real-time logs from all services |
| `make delete` | Stop and remove all containers and volumes |
| `make migrate` | Run Django database migrations |
| `make superuser` | Create an admin account interactively |
| `make shell` | Open Django management shell |

Run `make help` for the complete list of available commands.

### Environment Configuration

Default values work for local development. For custom configuration, create a `.env` file:

```bash
cp env.example .env
```

Key variables:

| Variable | Description | Default |
|----------|-------------|---------|
| `DB_NAME` | Database name | the_hive_db |
| `DB_USER` | Database user | postgres |
| `DB_PASSWORD` | Database password | postgres |
| `SECRET_KEY` | Django secret key | (generated) |
| `DEBUG` | Debug mode | True |
| `VITE_API_URL` | API endpoint for frontend | http://localhost:8000/api |

### Production Deployment

For production deployment:

```bash
# Build production containers
make prod-build

# Start production environment with demo data
make prod-demo

# Or without demo data
docker compose -f docker-compose.prod.yml up -d
docker compose -f docker-compose.prod.yml exec backend python manage.py migrate
docker compose -f docker-compose.prod.yml exec backend python manage.py collectstatic --noinput
```

Production requires:
- Properly configured `.env` file with secure credentials
- `DEBUG=False`
- Strong `SECRET_KEY`
- Configured `ALLOWED_HOSTS` and `CORS_ALLOWED_ORIGINS`
- Reverse proxy (Nginx) for SSL termination

### Troubleshooting

**Database connection errors:**
```bash
make delete
make demo
```

**Port already in use:**
- Frontend runs on port 5173
- Backend runs on port 8000
- Check if these ports are available or modify docker-compose.yml

**WebSocket chat not working:**
```bash
docker compose exec redis redis-cli ping
```
Expected response: `PONG`

**Complete reset:**
```bash
make delete    # Removes all containers, networks, and volumes
make demo      # Fresh rebuild with demo data
```

### Service URLs

| Service | URL |
|---------|-----|
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:8000/api |
| API Documentation (Swagger) | http://localhost:8000/api/docs |
| API Documentation (ReDoc) | http://localhost:8000/api/redoc |
| Django Admin | http://localhost:8000/admin |