# Installation Guide

Comprehensive installation guide for MyGarage covering Docker Compose, Docker Run, bare metal installation, and NAS deployments.

## Table of Contents

- [Docker Compose (Recommended)](#docker-compose-recommended)
- [Docker Run](#docker-run)
- [Bare Metal Installation](#bare-metal-installation)
- [Unraid Installation](#unraid-installation)
- [Synology NAS Installation](#synology-nas-installation)
- [PostgreSQL Setup](#postgresql-setup)
- [Reverse Proxy Configuration](#reverse-proxy-configuration)

---

## Docker Compose (Recommended)

### Basic Setup

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  mygarage:
    image: ghcr.io/homelabforge/mygarage:latest
    container_name: mygarage
    ports:
      - "8686:8686"
    volumes:
      - ./data:/data
    restart: unless-stopped
```

Start the container:

```bash
docker-compose up -d
```

### With PostgreSQL

For multi-user deployments or better performance:

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:16-alpine
    container_name: mygarage-postgres
    environment:
      POSTGRES_DB: mygarage
      POSTGRES_USER: mygarage
      POSTGRES_PASSWORD: CHANGEME_SECURE_PASSWORD
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: unless-stopped

  mygarage:
    image: ghcr.io/homelabforge/mygarage:latest
    container_name: mygarage
    depends_on:
      - postgres
    ports:
      - "8686:8686"
    volumes:
      - ./data:/data
    environment:
      - MYGARAGE_DATABASE_URL=postgresql+asyncpg://mygarage:CHANGEME_SECURE_PASSWORD@postgres:5432/mygarage
    restart: unless-stopped

volumes:
  postgres_data:
```

---

## Docker Run

For quick testing or simple deployments:

```bash
docker run -d \
  --name mygarage \
  -p 8686:8686 \
  -v $(pwd)/data:/data \
  --restart unless-stopped \
  ghcr.io/homelabforge/mygarage:latest
```

With PostgreSQL:

```bash
docker run -d \
  --name mygarage \
  -p 8686:8686 \
  -v $(pwd)/data:/data \
  -e MYGARAGE_DATABASE_URL=postgresql+asyncpg://user:password@postgres-host:5432/mygarage \
  --restart unless-stopped \
  ghcr.io/homelabforge/mygarage:latest
```

Replace `user`, `password`, and `postgres-host` with your PostgreSQL credentials.

---

## Bare Metal Installation

### Prerequisites

- Python 3.14 or higher
- Bun 1.3.4 or higher ([Install guide](https://bun.sh/docs/installation))
- Git

### Backend Setup

```bash
# Clone repository
git clone https://github.com/homelabforge/mygarage.git
cd mygarage/backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run migrations
python app/main.py  # Auto-runs migrations on first start
```

### Frontend Setup

```bash
# In a new terminal
cd mygarage/frontend

# Install dependencies
bun install

# Build for production
bun run build

# Or run development server
bun dev
```

### Running in Production

For bare metal production deployments, use a process manager like **systemd** or **supervisor**.

**Example systemd service** (`/etc/systemd/system/mygarage.service`):

```ini
[Unit]
Description=MyGarage Vehicle Tracker
After=network.target

[Service]
Type=simple
User=mygarage
WorkingDirectory=/opt/mygarage/backend
Environment="PATH=/opt/mygarage/backend/venv/bin"
ExecStart=/opt/mygarage/backend/venv/bin/python app/main.py
Restart=always

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
sudo systemctl enable mygarage
sudo systemctl start mygarage
```

---

## Unraid Installation

### Using Community Applications

1. Open Unraid web interface
2. Go to **Apps** tab
3. Search for "MyGarage"
4. Click **Install**
5. Configure:
   - **Port**: 8686 (or your preferred port)
   - **Data Path**: `/mnt/user/appdata/mygarage`
6. Click **Apply**

### Manual Docker Installation

1. Go to **Docker** tab
2. Click **Add Container**
3. Configure:
   - **Name**: MyGarage
   - **Repository**: `ghcr.io/homelabforge/mygarage:latest`
   - **Network Type**: Bridge
   - **Port**: 8686 → 8686
   - **Path**: `/data` → `/mnt/user/appdata/mygarage`
4. Click **Apply**

---

## Synology NAS Installation

### Using Container Manager (DSM 7.x)

1. Open **Container Manager**
2. Go to **Registry** and search for "mygarage"
3. Download `ghcr.io/homelabforge/mygarage`
4. Go to **Container** → **Create**
5. Select the mygarage image
6. Configure:
   - **Container Name**: mygarage
   - **Port**: Local 8686 → Container 8686
   - **Volume**: Create folder `/docker/mygarage/data` → Mount to `/data`
7. Click **Apply**

### Using Docker Compose (DSM 7.2+)

1. Create folder: `/docker/mygarage`
2. Create `docker-compose.yml` (see Docker Compose section above)
3. Open Terminal via SSH
4. Navigate to folder and run:
   ```bash
   cd /volume1/docker/mygarage
   sudo docker-compose up -d
   ```

---

## PostgreSQL Setup

### Why PostgreSQL?

- **Multi-user deployments**: Better concurrent access
- **Performance**: Faster queries with many records
- **Reliability**: Better data integrity and backup options
- **Scalability**: Handles thousands of service records

### Connection String Format

```
postgresql+asyncpg://username:password@hostname:port/database
```

### Environment Variable

```bash
MYGARAGE_DATABASE_URL=postgresql+asyncpg://mygarage:PASSWORD@localhost:5432/mygarage
```

### Migration from SQLite

1. Export data from MyGarage (Settings → Backup)
2. Set up PostgreSQL database
3. Update `MYGARAGE_DATABASE_URL` environment variable
4. Restart MyGarage (auto-runs migrations)
5. Import data (Settings → Restore)

---

## Reverse Proxy Configuration

### Traefik (Docker Labels)

Add to your `docker-compose.yml`:

```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.mygarage.rule=Host(`garage.example.com`)"
  - "traefik.http.routers.mygarage.entrypoints=https"
  - "traefik.http.routers.mygarage.tls.certresolver=letsencrypt"
  - "traefik.http.services.mygarage.loadbalancer.server.port=8686"
```

### Nginx

```nginx
server {
    listen 443 ssl http2;
    server_name garage.example.com;

    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    location / {
        proxy_pass http://localhost:8686;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Caddy

```
garage.example.com {
    reverse_proxy localhost:8686
}
```

---

## Health Checks

Add health check to Docker Compose:

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:8686/health"]
  interval: 30s
  timeout: 10s
  retries: 3
  start_period: 40s
```

---

## Next Steps

- [First Time Setup](First-Time-Setup.md) - Add your first vehicle
- [Authentication](Authentication.md) - Configure user accounts
- [Database Configuration](Database-Configuration.md) - Optimize your database
- [Reverse Proxy](Reverse-Proxy.md) - Advanced proxy configuration

## Troubleshooting

See the [Troubleshooting Guide](Troubleshooting.md) for common installation issues.
