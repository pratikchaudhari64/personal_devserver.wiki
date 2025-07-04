# Personal DevServer: Host Multiple Projects from Your Laptop

Turn your local machine into a public web server. Expose all services through one port that you can make available through tunneling tools of your choice (nginx/Cloudfare)

## Quick Start

```bash
git clone https://github.com/pratikchaudhari64/personal_devserver.git
cd personal_devserver
docker compose up --build -d
ngrok http --domain=<your-domain> 8000  # Makes it public
```

Done! Share your ngrok URL.

## Architecture

```
┌─────────────┐     ┌────────────────────────────────────────┐
│   Internet  │     │         Your Local Machine             │
│             │     │                                        │
│  Anyone can │     │  ┌──────────────────────────────────┐ │
│   access    │────▶│  │        Docker Network            │ │
│             │     │  │                                  │ │
└─────────────┘     │  │  ┌────────┐     ┌────────────┐  │ │
       ▲            │  │  │ Nginx  │────▶│ FastAPI    │  │ │
       │            │  │  │ :8000  │     │ Notion App │  │ │
       │            │  │  │        │     │ :5000      │  │ │
   ┌───────┐        │  │  │        │     └────────────┘  │ │
   │ ngrok │        │  │  │        │                      │ │
   │       │◀───────│  │  │        │────▶┌────────────┐  │ │
   └───────┘        │  │  │        │     │ Your Next  │  │ │
  Public URL        │  │  └────────┘     │   Project   │  │ │
                    │  │                 └────────────┘  │ │
                    │  └──────────────────────────────────┘ │
                    └────────────────────────────────────────┘
```

**How it flows:**
1. User hits `your-domain.ngrok.io/notionapp/`
2. ngrok → localhost:8000 → Nginx → notion_app:5000
3. Response travels back the same path

## Use Cases

- **AI Demo Hosting**: Share your LLM apps, RAG systems, or ML models without GPU cloud costs
- **Webhook Development**: Test Stripe, GitHub, Discord webhooks with real URLs instantly
- **Personal API Gateway**: Combine multiple microservices (auth, database, notifications) under one domain
- **Digital Garden**: Host your Obsidian notes, documentation wikis, or knowledge bases
- **Indie Hacker Toolkit**: Run multiple SaaS MVPs side-by-side for quick user testing
- **Homelab Gateway**: Expose your Jellyfin, Home Assistant, or game servers safely
- **Teaching Platform**: Each student project on a different route, all accessible for grading
- **Hackathon Command Center**: Rapid prototyping with instant public URLs for judges
- **Remote Development**: Code on your powerful desktop, access from anywhere
- **Blockchain Node Access**: Share your local Ethereum/Bitcoin nodes without exposing your IP

## Add New Projects

Just containerize your project and update the configurations in `docker-compose.yml` and `nginx/default.conf`. Restart Docker Compose and you're live.

That's it. Your laptop is now a multi-project web server.