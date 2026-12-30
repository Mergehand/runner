# Mergehand Runner

Production deployment templates, CI pipeline workflow definitions, and security reference for the [Mergehand](https://mergehand.com) runner.

- **Setup guide:** [https://mergehand.com/runner-setup](https://mergehand.com/runner-setup)
- **Security & EU data hosting:** [https://mergehand.com/security](https://mergehand.com/security)
- **Web application:** [https://app.mergehand.com](https://app.mergehand.com)

---

## Files in this repository

- [`docker-compose.yml`](./docker-compose.yml) — Docker Compose template for running the Mergehand runner on your own Linux, macOS, or Windows (WSL2) machine or VM.
- [`.env.example`](./.env.example) — Optional runner settings (`MERGEHAND_RUNNER_UPDATE=0`, per-run CPU/memory limits, custom Docker socket, log level).
- [`runner.env.example`](./runner.env.example) — Optional non-interactive API key / OAuth token configuration for Claude Code, Google Antigravity CLI, Cursor CLI, and OpenAI Codex CLI.
- [`examples/`](./examples) — Exact CI workflow files Mergehand provisions into your dedicated private `mergehand-runner-<id>` repository:
  - [`examples/github-actions.yml`](./examples/github-actions.yml) — GitHub Actions (Docker mode)
  - [`examples/gitlab-ci.yml`](./examples/gitlab-ci.yml) — GitLab CI (Docker mode via `docker:dind`)
  - [`examples/bitbucket-pipelines.yml`](./examples/bitbucket-pipelines.yml) — Bitbucket Pipelines (Docker mode on Runtime v3)
  - [`examples/forgejo-actions-docker.yml`](./examples/forgejo-actions-docker.yml) — Forgejo Actions (Docker mode)
  - [`examples/forgejo-actions-process.yml`](./examples/forgejo-actions-process.yml) — Forgejo Actions (process mode for `forgejo-runner` hosts without Docker)
- [`SECURITY.md`](./SECURITY.md) — Container isolation, dedicated egress firewall container, Docker socket boundary, self-update model, and `docker inspect` verification commands.

---

## Choosing a runner mode

| Aspect | CI pipeline runner | Docker runner on your machine / VM |
|---|---|---|
| **Local installation** | None — runs on GitHub Actions, GitLab CI, Bitbucket Pipelines, or Forgejo Actions | Docker Engine 26+ and Docker Compose 2.24+ |
| **Where containers run** | Inside a dedicated private `mergehand-runner-<id>` repository on your code host | On your own server, workstation, or dedicated VM |
| **Custom project image & check services** | Full Docker support on GitHub, GitLab, Bitbucket, and Forgejo (Docker mode); skipped only in Forgejo process mode | Full support (custom project Docker image + database/cache containers) |
| **Availability** | Wakes automatically on demand when work is queued; shuts down after inactivity | Always connected while your machine is running; work waits in queue when offline |
| **Host Docker socket** | Scoped to the CI job VM (or `docker:dind` service) | Mounts `/var/run/docker.sock` on that host (root-equivalent — use a dedicated machine or VM) |
| **Private network access** | Reaches what your CI runner can reach | Reaches repositories on your own GitLab or Forgejo, private registries, and internal services on your network |

Each member uses their own runner paired with their own AI sign-in or API key.

---

## Option 1: CI pipeline runner (zero local installation)

1. Sign in to [app.mergehand.com](https://app.mergehand.com) and open **My account → My runner**.
2. Select **CI pipeline runner** and choose a connected project on **GitHub**, **GitLab**, **Bitbucket Cloud**, or **Forgejo** (including Codeberg).
3. Mergehand creates a dedicated **private** `mergehand-runner-<id>` repository in your namespace, commits the workflow file matching [`examples/`](./examples), and writes the masked `MERGEHAND_RUNNER_TOKEN` secret plus the AI provider key you enter in the wizard directly to your code host's CI secrets (Mergehand never stores your AI key).
4. When work is queued, Mergehand triggers the workflow automatically; after inactivity (default 20 minutes), the runner saves non-sensitive caches (clones, package caches, agent transcripts) and exits.

---

## Option 2: Docker runner on your machine or VM

### Requirements

- **Linux (x86_64)** with Docker Engine 26+ and Docker Compose 2.24+, or **Windows** via WSL2 + Docker Desktop.
- **Linux (ARM64):** native `linux/arm64` images are published, though ARM64 hosts have not been tested yet.
- **macOS (Apple Silicon or Intel):** Docker Desktop with at least **8 GB RAM** allocated to its VM (native images for both architectures).
- **Resources:** ~4 vCPU, 8 GB RAM, and 40 GB free disk space for one active run on a medium-sized repository.
- **Dedicated machine or VM recommended:** `/var/run/docker.sock` grants root-equivalent access to that Docker host (see [`SECURITY.md`](./SECURITY.md)).
- **Network:** outbound HTTPS / WSS (`443`) to `app.mergehand.com` and `registry.mergehand.com` only — no inbound port is opened.

### 1. Start and pair the runner

In [app.mergehand.com](https://app.mergehand.com), open **My account → My runner → Local Docker** and download `docker-compose.yml` into an empty directory (pre-filled with the current `MERGEHAND_RUNNER_IMAGE` tag and a one-time `MERGEHAND_PAIR_CODE`):

```sh
mkdir mergehand-runner && cd mergehand-runner
# Save the downloaded docker-compose.yml here, then run:
docker compose up -d
docker compose logs -f runner
```

Once the log prints `connected to the server`, the one-time pairing code has been exchanged for a persistent token in the `mergehand-runner-prod-state` volume. To re-pair an existing runner later:

```sh
docker compose exec runner mergehand-runner pair <one-time-code>
```

### 2. Sign in to your AI coding agent

**Interactive CLI sign-in (stored only in your local Docker volumes):**

```sh
docker compose exec runner mergehand-runner login anthropic
docker compose exec runner mergehand-runner login google
docker compose exec runner mergehand-runner login openai

# Check sign-in status:
docker compose exec runner mergehand-runner status
```

**Non-interactive API key or OAuth token (`runner.env`):**

Copy [`runner.env.example`](./runner.env.example) to `runner.env` next to `docker-compose.yml`, fill in the key for your provider (required for **Cursor CLI**, optional for the others), and apply:

```sh
docker compose up -d runner
```

### 3. Optional: Disable automatic self-updates (`MERGEHAND_RUNNER_UPDATE=0`)

By default, when Mergehand deploys a new release, a Docker runner pulls the matching tag from the **same registry and repository** it was started from and replaces its own container without interrupting active run containers.

To disable automatic self-updates and upgrade manually, create `.env` next to `docker-compose.yml`:

```dotenv
MERGEHAND_RUNNER_UPDATE=0
MERGEHAND_RUNNER_IMAGE=registry.mergehand.com/mergehand-runner:<version>
```

Apply with `docker compose up -d runner`. To upgrade manually later, update `MERGEHAND_RUNNER_IMAGE` (or download a fresh `docker-compose.yml` in the app) and run `docker compose pull && docker compose up -d`.

### 4. Uninstall

```sh
docker compose down -v
```

---

## Commercial AI provider recommendations

- **Gemini (Google Antigravity CLI):** For business code and automations, use the Paid Gemini API tier in Google AI Studio or commercial Google Cloud terms (Vertex AI or a corporate Google Cloud project).
- **Cursor CLI:** Keep Privacy Mode enabled.
- **OpenAI Codex CLI:** For business code, use commercial terms (OpenAI API, ChatGPT Team/Business, or ChatGPT Enterprise) or disable training in ChatGPT Data Controls.

---

## License & Trademarks

The configuration templates, CI workflow YAML examples, and documentation files in this repository are licensed under the [MIT License](./LICENSE). The Mergehand Runner container images (`registry.mergehand.com/mergehand-runner`, `registry.mergehand.com/mergehand-ci-runner`, `registry.mergehand.com/mergehand-agent`) and the Mergehand Service (`https://app.mergehand.com`) are proprietary software governed by the [Mergehand Terms of Service](https://mergehand.com/legal/terms).

Mergehand is not made, endorsed or sponsored by Anthropic, Google LLC, Anysphere, Inc. or OpenAI. Claude and Claude Code are trademarks of Anthropic, PBC. Google and Gemini are trademarks of Google LLC. Cursor is a trademark of Anysphere, Inc. OpenAI, ChatGPT and Codex are trademarks of OpenAI.
