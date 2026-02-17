# 🤖 DailysBot — Automated Standup Generator

An n8n workflow that automatically generates a daily standup update by pulling data from GitHub and Notion, then formatting it with Google Gemini AI.

## What it does

Every morning at 8:00 AM, the workflow:

1. Fetches your open and recently updated **Pull Requests** from GitHub
2. Fetches your **Notion tickets** (In Progress, recently updated)
3. Fetches **Code Reviews** you completed
4. Merges all the data and builds a context-rich prompt
5. Sends it to **Google Gemini** to generate a natural, professional standup message

## Tech Stack

- [n8n](https://n8n.io/) — workflow automation (self-hosted)
- GitHub API — PR and review data
- Notion API — ticket/task data
- Google Gemini (PaLM) — AI standup generation
- Docker — container runtime

## Project Structure

```
daily-bot/
├── docker-compose.yml       # n8n container setup
├── .gitignore               # excludes sensitive files
├── workflows/
│   └── P3FlKBuNKKnJoW2DbFwEV.json   # main workflow
└── README.md
```

## Setup

### Prerequisites

- Docker and Docker Compose installed
- A GitHub Personal Access Token (with `repo` and `read:user` scopes)
- A Notion integration token
- A Google Gemini API key

### 1. Clone the repo

```bash
git clone https://github.com/psanchezp31/daily-bot.git
cd daily-bot
```

### 2. Start n8n

```bash
docker compose up -d
```

n8n will be available at `http://localhost:5678`.

### 3. Import the workflow

1. Go to **Workflows → Import from file**
2. Select `workflows/P3FlKBuNKKnJoW2DbFwEV.json`

### 4. Set up credentials

In n8n go to **Credentials** and create the following:

| Credential | Type | Used by |
|---|---|---|
| GitHub account | GitHub API | Get PRs, Search Reviews, Get Reviews per PR |
| Notion account | Notion API | Get Tickets |
| Google Gemini API | Google PaLM API | Message a model |

> ⚠️ Never hardcode tokens directly in workflow nodes. Always use n8n's credential manager.

### 5. Activate the workflow

Toggle the workflow to **Active** — it will run automatically every day at 8:00 AM.

## Version Control

Workflows are exported as JSON and committed to this repo. To update after making changes in n8n:

```bash
# Export from container
docker exec n8n n8n export:workflow --all --separate --output=//home/node/.n8n/workflows/

# Copy to local
docker cp n8n:/home/node/.n8n/workflows ./workflows

# Safety check — make sure no secrets are in the file
grep -i "ghp_\|token\|bearer" workflows/*.json

# Commit and push
git add workflows/
git commit -m "update: describe what changed"
git push origin main
```

## License

MIT
