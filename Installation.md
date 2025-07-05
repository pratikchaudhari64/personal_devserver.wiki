# Installation

## Requirements

- Docker Desktop
- Git
- Tunneling tool (ngrok/Cloudflare)

## Setup Steps

### 1. Clone Repository
```bash
git clone https://github.com/pratikchaudhari64/personal_devserver.git
cd personal_devserver
```

### 2. Start Services
```bash
docker compose up --build -d
```

### 3. Verify Installation
```bash
# Check services
docker ps

# Test locally
curl http://localhost:8000
curl http://localhost:8000/notionapp/
```

## Tunneling Setup

### ngrok (Free)
```bash
# Install ngrok
brew install ngrok  # macOS
# or download from ngrok.com

# Run tunnel
ngrok http 8000
```

### ngrok (Custom Domain)
```bash
ngrok http --domain=yourapp.ngrok.io 8000
```

### Cloudflare Tunnel
```bash
cloudflared tunnel --url http://localhost:8000
```

## Ports Used

- `8000` - Nginx (main entry)
- `5000` - Notion App (internal)
- Add your ports in docker-compose.yml

## Next Steps

- [[Adding Projects]] - Add your first project
- [[Troubleshooting]] - If something goes wrong