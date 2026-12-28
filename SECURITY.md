# Mergehand Runner Security Architecture

Report security vulnerabilities privately to **[security@mergehand.com](mailto:security@mergehand.com)** ([`https://mergehand.com/.well-known/security.txt`](https://mergehand.com/.well-known/security.txt)).

Full security and EU data hosting overview: **[https://mergehand.com/security](https://mergehand.com/security)**

---

## 1. Host Docker socket = root-equivalent access on that machine

- **Docker runner on your machine:** `docker-compose.yml` mounts `/var/run/docker.sock` so the runner can start fresh sibling containers for each agent run, check service, and isolated Git push. **Access to the Docker socket is root-equivalent on that Docker host.**
- **Recommendation:** Run the Docker runner on a **dedicated virtual machine or server**, not on a personal laptop holding unrelated secrets.
- **Zero-local-install alternative:** Use the **CI pipeline runner** so everything runs inside a dedicated private `mergehand-runner-<id>` repository on your code host's CI runner VM (or isolated `docker:dind` service on GitLab CI).

---

## 2. What the AI agent container gets (and never gets)

- **Fresh ephemeral container per run:** Every analysis, implementation, review, or test step runs in a clean container that is removed when the step ends.
- **Unprivileged user & dropped capabilities:** The agent runs as `uid 1000`, without `/var/run/docker.sock`, with `--security-opt no-new-privileges`, and with a PID limit (`4096`).
- **Scoped filesystem:** Base repository clones are mounted read-only (`:ro`). Implementation works in an isolated task working copy, and code review uses a separate `repos-cr` volume.
- **No write tokens:** The agent container holds no credentials to push branches, open merge requests, or post to your issue tracker.

---

## 3. Dedicated egress firewall container (`mergehand-fw-<run>`)

- **Separate network-namespace container:** Before starting an agent run container, the runner starts a dedicated firewall container (`mergehand-fw-<run>`) from the clean base image — without project mounts, project environment variables, or credentials — holding `NET_ADMIN` and `NET_RAW` only inside its own network namespace.
- **Agent container cannot alter firewall rules:** The agent container joins that network namespace (`--network container:mergehand-fw-<run>`) **without `NET_ADMIN` or `NET_RAW`**, so even custom project environment builds cannot flush `iptables` or tamper with DNS resolution.
- **Allowlist & fail-closed startup:** Outbound traffic is restricted to your code host, issue tracker, selected AI provider, package registries, and project-allowed domains (IPv6 egress is closed). If the firewall cannot apply its rules, the run aborts before the agent starts.
- **Limitation:** Filtering works on resolved IP addresses while DNS stays open; treat it as a strong barrier, not an absolute guarantee against DNS tunneling.

In **Forgejo Actions process mode** (when `forgejo-runner` has no Docker), the agent runs under an unprivileged OS user isolated from Git push scripts (separate OS user), with per-user `iptables` egress rules when the container has `NET_ADMIN`; without `NET_ADMIN`, runs refuse to start unless the member explicitly opts in to running without a firewall.

---

## 4. Server-controlled Git push & human approval

- **Two mandatory human approvals:** No code is written before plan approval, and **the first `git push` never happens before you approve the tested result**.
- **Isolated push execution:** Pushes run in a **separate container without the agent** (or separate OS user in CI process mode) after deterministic checks verify branch ancestry and commit authorship.
- **Deterministic sensitive-file warnings:** Before you approve a push, Mergehand inspects `git diff` deterministically and flags changes to CI workflows, agent config, dependencies, or infrastructure paths.

---

## 5. Where credentials and data live

| Data | Location | Access |
|---|---|---|
| **Repository clones & builds** | Only on your runner | Built and tested on your runner; the Mergehand server has no repository clones (logs, diffs, and environment proposals can contain code excerpts) |
| **AI sign-in, OAuth token, or API key** | Only on your runner (`claude`/`gemini`/`cursor`/`codex` volumes, `runner.env`, or CI secrets) | Only the agent container on your runner; never sent to the Mergehand server |
| **Code host & issue tracker tokens** | Mergehand PostgreSQL database in Falkenstein, Germany (Hetzner Online GmbH), encrypted with `AES-256-GCM` | Mergehand server (UI and logs show only the last 4 characters) |

---

## 6. Self-update trust model and pinning (`MERGEHAND_RUNNER_UPDATE=0`)

- **During runs:** The server sends structured run descriptions. On a Docker runner, the commands in them run only inside containers, never directly on the host. The runner resolves every path under its own directories and refuses a path outside them, the host network and a fixed list of variables reserved for hardening the run.
- **Automatic self-update (default):** On server upgrades, a Docker runner pulls the new `mergehand-runner:<version>` tag **only from the same registry and repository** it is currently running from (any foreign registry or repository is rejected).
- **Image signing:** Before the update the runner verifies the signature of the new image with the public key it carries inside and pulls exactly the signed digest. The private key is not on the Mergehand server. Without a valid signature the runner stays on its current version. The first installation and a manual update are not covered: `docker compose` pulls the image without checking the signature.
- **Manual updates:** Set `MERGEHAND_RUNNER_UPDATE=0` (and `MERGEHAND_RUNNER_IMAGE=registry.mergehand.com/mergehand-runner:<version-or-digest>`) in `.env` next to `docker-compose.yml`, then run `docker compose up -d runner`. CI pipeline runners always run with `MERGEHAND_RUNNER_UPDATE=0`.

---

## 7. Verify isolation on your host with `docker inspect`

```sh
# List active runner, per-run firewall, and agent run containers:
docker ps --filter "label=mergehand.runner" --format "table {{.Names}}\t{{.Image}}\t{{.Status}}"

# Verify the agent run container has no Docker socket, runs unprivileged,
# shares the firewall container's network namespace, and drops capabilities:
docker inspect <agent-run-container> --format '
User:       {{.Config.User}}
Network:    {{.HostConfig.NetworkMode}}
CapAdd:     {{.HostConfig.CapAdd}}
CapDrop:    {{.HostConfig.CapDrop}}
SecOpt:     {{.HostConfig.SecurityOpt}}
Mounts:     {{range .Mounts}}{{.Source}} -> {{.Destination}} ({{.Mode}}) | {{end}}'

# Inspect active egress allowlist rules in the firewall container:
docker exec <mergehand-fw-container> iptables -S
```
