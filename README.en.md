<p align="center">
  <img src="apps/web/public/logo.png" width="104" alt="WeTalk">
</p>

<h1 align="center">WeTalk</h1>

<p align="center">
  <b>A lightweight social network for short posts.</b><br>
  Post in 280 characters, follow other users, and ask the AI assistant what you missed. The assistant runs on your own server.
</p>

<p align="center">
  <a href="https://github.com/WeTalk-com/WeTalk/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/WeTalk-com/WeTalk/ci.yml?branch=main&style=flat-square&label=CI" alt="CI"></a>
  <img src="https://img.shields.io/badge/Next.js-React-0A0A0A?style=flat-square" alt="Next.js and React">
  <img src="https://img.shields.io/badge/Node.js-Express-339933?style=flat-square" alt="Node.js and Express">
  <img src="https://img.shields.io/badge/Docker-ready-2496ED?style=flat-square" alt="Docker ready">
  <img src="https://img.shields.io/badge/AI-local%20LLM-F7931E?style=flat-square" alt="Local AI">
  <img src="https://img.shields.io/badge/MCP-ready-6366F1?style=flat-square" alt="MCP ready">
</p>

<p align="center">
  <a href="README.md">Français</a> · <b>English</b>
</p>

<p align="center">
  <a href="#features">Features</a> •
  <a href="#wetalk-ai">AI</a> •
  <a href="#get-started">Get started</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#security-and-privacy">Security</a>
</p>

## Features

### Short posts
A post holds up to 280 characters. Add tags to sort your posts by topic.

### Chronological feed
Your feed shows posts from the people you follow, newest first. No ranking algorithm picks what you see.

### Comments and replies
Like a post, comment on it, or reply to a comment. Each reply appears under the comment it answers.

### Notifications
WeTalk notifies you of activity on your account. A counter shows how many notifications you haven't read.

### And also

- Your profile shows your name, a short bio, your profile picture and all your posts.
- User search finds other accounts.
- You can switch between a light and a dark theme.
- The interface is available in English and French.
- The layout is designed for phones first and adapts to desktop screens.

## WeTalk AI

WeTalk has an assistant that can act on your account. Type a request in the chat, and the assistant runs it.

- **"What did I miss?"** The assistant reads your unread notifications and your feed, then writes a short summary.
- **"Post this for me."** The assistant publishes the post on your account.
- **"Find someone who..."** The assistant searches WeTalk users.

The assistant runs on a local model through Ollama. Your conversations stay on your server. Each user has a separate chat history.

<details>
<summary>How it works</summary>

- **Model.** WeTalk uses `qwen3:4b` with [Ollama](https://ollama.com) by default. Set `AGENT_MODEL` in `.env` to change it. On a laptop or a machine without a GPU, use `qwen3:1.7b`.
- **Documents.** At startup, the agent service indexes the `docs/*.txt` files in ChromaDB, so the assistant can answer from them. The code is in `apps/agent/rag/`.
- **Agent loop.** `apps/agent/agent.py` runs a ReAct loop. The model picks a tool, the agent runs it, and the model reads the result. All users share one `AgentRuntime`, which holds the MCP connection, the tool catalog and the model client. Each user has a `Conversation` that keeps their last 10 messages. Several users can chat at the same time.
- **Tools.** `apps/agent/mcp-server/server.py` is an [MCP](https://modelcontextprotocol.io) server. It calls the gateway with the user's JWT. The code adds the JWT to each call, and the model never sees it.

| Tool | What it does |
| :--- | :--- |
| `create_post(text)` | Publishes a post with `POST /posts` |
| `get_my_briefing()` | Summarizes unread notifications and the feed |
| `search_users(query)` | Finds users with `/users?search=` |

`POST /api/chat` requires a valid JWT, sent in the `wetalk_session` cookie or a Bearer header. Inactive sessions expire after a set time. When the session limit is reached, the agent removes the least recently used session first.

</details>

## Get started

WeTalk runs in Docker. You need [Docker Desktop](https://www.docker.com/products/docker-desktop/), or Docker Engine with Compose.

```bash
cp .env.example .env    # then fill in your secrets
./run.sh                # Windows: .\run.ps1
```

The script builds and starts every service, then downloads the AI model. When it finishes, open http://localhost.

<details>
<summary>Useful commands</summary>

```bash
# Start manually
docker compose up --build -d

# Download the AI model (once)
docker compose exec ollama ollama pull qwen3:4b

# Chat with the assistant from the terminal
docker compose exec -it agent python -m agent.agent

# Re-index the assistant's documents after editing docs/*.txt
docker compose exec agent python -m agent.rag.ingest

# Hot-reload the agent code in development
docker compose watch
```

</details>

## Architecture

WeTalk is split into microservices behind one gateway. Each service has its own database, so you can update or scale one service without touching the others.

WeTalk uses Next.js, React, Tailwind CSS, Node.js, Express, PostgreSQL, MongoDB, Redis, Docker, Ollama and ChromaDB.

<details>
<summary>Diagram and services</summary>

![Architecture](img_archi.png)

```mermaid
flowchart TB
    subgraph Client["Client"]
        direction LR
        U["User"]
        M["Moderator"]
        A["Administrator"]
        FE["Next.js / React<br/>(Mobile-first, Responsive)"]
        U --> FE
        M --> FE
        A --> FE
    end

    subgraph Server["Server"]
        GW["API Gateway<br/>(Single entry point · Nginx)"]

        subgraph Services["Microservices (Node.js / Express)"]
            direction LR
            AUTH["Auth Service<br/>(JWT authentication)"]
            USER["User Service<br/>(Profiles, followers)"]
            POST["Post Service<br/>(Posts, likes, comments, tags)"]
        end

        GW --> AUTH
        GW --> USER
        GW --> POST
    end

    subgraph Data["Data"]
        direction LR
        PG_AUTH[("PostgreSQL<br/>Auth DB")]
        PG_USER[("PostgreSQL<br/>User DB")]
        MG_POST[("MongoDB<br/>Post DB")]
    end

    FE -->|HTTPS / REST · Axios| GW

    AUTH -->|Sequelize| PG_AUTH
    USER -->|Sequelize| PG_USER
    POST -->|Mongoose| MG_POST
```

| Service | Role |
| :--- | :--- |
| Gateway | Nginx server that routes each request to the right service |
| Auth | Sign-up, login, sessions |
| Users | Profiles, search, followers |
| Posts | Posts, likes, comments, tags, feed |
| Notifications | Activity notifications |
| Messages | Private messaging |
| Media | Image uploads |
| Agent | AI assistant, with FastAPI, Ollama and ChromaDB |

Each component runs in its own Docker container. `docker-compose` starts the containers and connects them.

</details>

<details>
<summary>API documentation (Swagger)</summary>

Each microservice serves interactive OpenAPI documentation through the gateway on port 80. Keep the trailing slash in the URL.

| Service | URL |
| :--- | :--- |
| Auth | http://localhost/api-docs/auth/ |
| Users | http://localhost/api-docs/users/ |
| Posts | http://localhost/api-docs/posts/ |
| Notifications | http://localhost/api-docs/notifications/ |
| Messages | http://localhost/api-docs/messages/ |
| Media | http://localhost/api-docs/media/ |

</details>

## Security and privacy

- Protected endpoints require a JWT.
- Each service accepts requests only from the origins listed in its CORS settings.
- Each account has one role: user, moderator or administrator. An administrator can create accounts with any role.
- The assistant runs on a local model, so WeTalk sends no conversation to an outside AI service.
- You host WeTalk yourself, and your data stays in your own databases.
