<a href="https://claude.ai"><img src="made-with-claude.png" height="32" alt="Made with Claude"></a>

# VPS Agent Manager

This system turns GitHub issues into code. You open an issue. A Claude agent reads it, writes the code, and opens a pull request (PR) for review.

The system runs on [`ai.memention.net`](https://ai.memention.net).

## How it works

1. Open a GitHub issue that describes the change you want.
2. GitHub sends a webhook, and the server starts work on the issue.
3. The server posts a comment on the issue to say that the agent started.
4. Claude does the task in an isolated git worktree.
5. When Claude finishes, the server opens a PR for review.
6. The agent posts a summary comment on the issue and closes the issue.

If a step fails, the server posts a different comment. This comment gives the exit code, the failed stage, and the last output. The issue stays open, and the server does not open a PR.

## Architecture

```mermaid
graph TD
    I[GitHub issue] --> W[webhook-receiver.py]
    N[nginx reverse proxy, HTTPS] --> W
    W --> M[monitor-issues.sh<br/>gets the issue, writes issue-N.md]
    M --> R[run-agent.sh<br/>makes the worktree, runs Claude, reads the output]
    R --> P[Push the branch and open a PR]
```

A post-merge git hook restarts a systemd service when the files of that service change. GitHub Actions builds and deploys the Flutter web apps. The server does not build them.

## Deploy pipeline

```mermaid
graph TD
    A[Push to main / Merge PR] --> B[GitHub sends webhook]
    B --> C[webhook-receiver.py]
    C --> D[git pull on server]
    D --> E[post-merge hook runs]
    E --> F{What changed?}
    F -->|Service files| G[systemctl restart service]
    F -->|Other files| I[No action]

    J[Push to main that changes projects/**/lib or pubspec] --> K[GitHub Actions]
    K --> L[flutter build web for each matrix project]
    L --> M[rsync into ~/vps-ai/projects/<name>/build/web/]
    M --> N[POST event to /status/log]

    style G fill:#81C784,color:#000
    style L fill:#FFB74D,color:#000
    style M fill:#4FC3F7,color:#000
```

**Key points:**
- Git does not store build output. CI builds the Flutter apps and copies them to the server with `rsync`. The copy uses a restricted SSH key (`rrsync -wo`).
- The server does not have Flutter. It only serves the deployed files.
- The workflow adds the `--base-href /<project-name>/` flag.
- A new Flutter project needs no workflow change. The workflow finds each `projects/*/` directory that has a `pubspec.yaml`.
- The [status page](https://ai.memention.net/status) has a "Recent Events" panel. CI posts deploy results to this panel with `POST /status/log`.

In a local checkout, `make` shows a menu of the common actions:

- `make deploy` runs the checks and pushes `main`. Then it waits for the server to pull `main`, or pulls it directly. Last, it does the steps that a pull does not do. It installs changed git hooks again and restarts the webhook receiver if that file changed.
- `make externals` shows which copied files are older than their source repos. These sources are the agent-setup docs, the agent skills, and the aihealth tool.
- `make server_status`, `make logs`, `make run_issue N=<n>`

## Setup

```bash
# One-time server provisioning
sudo bash setup-server.sh

# Create config
cat > .env.issues << 'EOF'
GITHUB_TOKEN=<fine-grained-pat>
GITHUB_REPO=epatel/vps-ai
WEBHOOK_SECRET=<random-secret>
EOF
chmod 600 .env.issues

# Optional: code-health feedback for agents (aihealth, pinned, in a tool venv.
# run-agent.sh links it into each issue worktree.)
python3 -m venv .venv && .venv/bin/pip install "git+https://github.com/epatel/ai-health@ff7f011ae6d01ed4f44a18a617541167dc070725"  # v0.3.1
```

Some settings are not in this repo, and you must make them by hand. Refer to [Manual configuration](#manual-configuration).

## Usage

Open an issue. The agent does the rest.

```bash
# Start the agent manually for one issue
bash monitor-issues.sh <issue_number>

# Watch logs
tail -f .issues-monitor.log
tail -f .agent-issue-N.log
```

## Manual configuration

### GitHub fine-grained PAT

Create a token at GitHub → Settings → Developer settings → Fine-grained personal access tokens. Limit it to the `epatel/vps-ai` repo, and give it these permissions:
- **Issues**: Read and write
- **Pull requests**: Read and write
- **Contents**: Read and write

Put the token in `.env.issues` as `GITHUB_TOKEN`.

### GitHub webhook

In the repo, go to **Settings → Webhooks** and create a webhook with these values:
- **URL:** `https://ai.memention.net/webhook`
- **Content type:** `application/json`
- **Secret:** the same value as `WEBHOOK_SECRET` in `.env.issues`. The secret is mandatory. Without it, the receiver refuses every webhook with 403.
- **Events:** **Issues**, **Pull requests**, and **Pushes**. An Issues event starts the agent. A Pull requests or Pushes event starts a fast-forward `git pull` and the post-merge hook on the server.

A pull never commits or deletes files on the server. If the server has changes to tracked files, the pull fails. `make server_status` shows these changes.

### Nginx

Nginx is the single public entry point for all of `ai.memention.net`. It handles TLS and sends webhook and service requests to their local ports. It also serves static and Flutter web projects directly from disk.

The config is at `/etc/nginx/sites-available/ai.memention.net`. The file in `sites-enabled` is a symlink to it, so always edit the `sites-available` copy. Git tracks an exact copy in [`nginx/ai.memention.net.conf`](nginx/ai.memention.net.conf). After you edit the live config, commit the new copy (`make nginx_pull` in a local checkout). `make server_status` shows whether the two files match.

The config has one `location` block for each project, before a catch-all block that serves the landing page. The block type depends on the project type:

- **Static sites:** an `alias` to the project directory
- **Flutter web apps:** an `alias` to `build/web/`, plus `try_files` for SPA routing
- **Python / HTTP services:** a `proxy_pass` to the local port of the service
- **WebSocket services:** a separate block with `proxy_http_version 1.1` and the `Upgrade` headers
- **Webhook:** a `proxy_pass` to the local webhook receiver

Nginx uses the longest matching prefix, and the root `location /` is an `alias` for the landing page. Thus you must put each new project block **before** the catch-all. If you do not, the catch-all hides it. After an edit, test the config and reload nginx:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

### Systemd service

The webhook receiver runs as a systemd service. `setup-server.sh` has the service definition. If the service file changes, reload systemd and restart the service manually:
```bash
sudo systemctl daemon-reload
sudo systemctl restart vps-ai-webhook
```

### Flutter deploy SSH key

GitHub Actions deploys Flutter builds with `rsync` over SSH. This needs two repo secrets and one `authorized_keys` entry. You make them one time:

- `DEPLOY_SSH_KEY`: the private ed25519 key for the deploy user
- `DEPLOY_KNOWN_HOSTS`: the output of `ssh-keyscan -t ed25519 ai.memention.net`
- The matching public key on the VPS, with the prefix `command="rrsync -wo /home/epatel/vps-ai/projects",no-pty,no-agent-forwarding,no-port-forwarding,no-X11-forwarding`. With this prefix, the key can only `rsync` into project subdirectories.

### Status page event log

The status page has a `POST /status/log` endpoint for deploy events and other notifications. The page keeps the last 200 events on disk in `projects/status-page/.events.jsonl`. The "Recent Events" panel shows the last five.

The endpoint requires a Bearer token (`STATUS_LOG_TOKEN`). You set this token in two places:

- The `status-page.service` systemd unit on the server, in the drop-in file `/etc/systemd/system/status-page.service.d/env.conf`
- The `STATUS_LOG_TOKEN` GitHub Actions secret, which the Flutter workflow uses

To post an event from any computer:
```bash
curl -fsS -m 5 -X POST https://ai.memention.net/status/log \
  -H "Authorization: Bearer $STATUS_LOG_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"source":"manual","message":"deployed v1.2"}'
```

## Projects

The projects that agents create are in `projects/`. Systemd runs the services. To restart a service on deploy, add an entry for it to `hooks/post-merge`.

| Project | Description |
|---------|-------------|
| [asteroids](projects/asteroids/) | Multiplayer Asteroids arcade game with WebSocket networking |
| [badge](projects/badge/) | Designs e-paper badges and writes them over BLE |
| [bellman](projects/bellman/) | Self-guided pub-walk mystery game through five taverns in Gamla stan (mobile-first single-page web app) |
| [breakout](projects/breakout/) | Classic Breakout brick-breaker game (single-page HTML) |
| [calender](projects/calender/) | Printable A4 month calendar with per-day notes and Swedish red days (single-page HTML) |
| [drop](projects/drop/) | Sends text, links, images, and files between paired devices at once (PWA) |
| [emoji-mixer](projects/emoji-mixer/) | Browser emoji collage tool. Arrange and change emojis, then export a transparent PNG |
| [flutter_demo](projects/flutter_demo/) | Flutter web demo app |
| [landing](projects/landing/) | The root landing page at `/`, and standalone pages in its subdirectories. For example, [test-hdr](projects/landing/test-hdr/) at `/test-hdr/` shows a dropped image in HDR. It reads the HDR metadata in the browser and applies an Ultra HDR gain map if the image has one. Then it shows how far the image goes above SDR white |
| [poem](projects/poem/) | A poem about work with AI |
| [quiz](projects/quiz/) | Realtime multiplayer trivia game (Kahoot-style) with room codes and a live leaderboard (Python aiohttp + WebSocket) |
| [scramble](projects/scramble/) | Vectrex-style arcade flight shooter with terrain and enemies |
| [status-page](projects/status-page/) | Server status dashboard with metrics graphs and a deploy/event log (Python + systemd service) |
| [todo-api](projects/todo-api/) | REST API for todos with JWT auth (Python/Flask) |
| [todo-app](projects/todo-app/) | Flutter web frontend for the todo API |
| [trumps48hours](projects/trumps48hours/) | Sci-fi countdown timer with particle effects |
