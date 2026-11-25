# Containers & Orchestration — Docker · Portainer · Vaultwarden · Kubernetes

Learning container fundamentals by running a Docker environment managed through Portainer, self-hosting tools (starting with a Vaultwarden password manager) as containers, and building toward Kubernetes — with container-security practice as the through-line for the SOC/defensive track.

> **Status:** In progress (just started)
> **Tools:** Docker, Portainer, Vaultwarden, Kubernetes (k3s, planned), Trivy
> **Host:** Kali Linux (Docker engine)

> **Opsec note:** All configs here are sanitized. Real IPs, hostnames, domains, and credentials are redacted or replaced with placeholders. **Never commit real secrets, admin tokens, or `.env` files** — see [`.env.example`](.env.example). Values in `<angle brackets>` are examples to replace locally.

---

## Contents

1. [Summary](#1-summary)
2. [Architecture](#2-architecture)
3. [Container fundamentals (learning log)](#3-container-fundamentals-learning-log)
4. [Install Docker](#4-install-docker)
5. [Portainer (management plane)](#5-portainer-management-plane)
6. [Self-hosted: Vaultwarden](#6-self-hosted-vaultwarden)
7. [Container security notes](#7-container-security-notes)
8. [Kubernetes (in progress)](#8-kubernetes-in-progress)
9. [Lessons learned](#9-lessons-learned)
10. [Next steps](#10-next-steps)

---

## 1. Summary

**Objective:** Learn container fundamentals by managing a Docker environment through Portainer, and host self-hosting tools usable across the home lab.

**What it does now:** Portainer is stable on a Docker engine on the Kali Linux host. Self-hosted services (starting with a Vaultwarden password manager) are being added as containers.

**Security relevance:** Containers are directly SOC-relevant — image provenance and scanning, least-privilege/non-root containers, network isolation between stacks, secrets handling, and monitoring container logs. This lab is where I practice all of that.

---

## 2. Architecture

```text
 Kali Linux host
   └─ Docker engine
        ├─ Portainer (management plane, UI :9443)
        ├─ Vaultwarden stack  (password manager)  ── reverse proxy ──> clients
        └─ future stacks / k3s cluster
```

```mermaid
flowchart TD
    H[Kali Linux Host] --> D[Docker Engine]
    D --> P[Portainer - mgmt plane]
    D --> V[Vaultwarden - password manager]
    D --> F[Future stacks / k3s]
    P -. manages .-> V
    P -. manages .-> F
```

---

## 3. Container fundamentals (learning log)

- **Images vs. containers vs. layers** — an image is a read-only, layered template; a container is a running (writable-top-layer) instance of one. Rebuilding only re-does changed layers, which is why layer order matters for cache.
- **Registries** — images come from registries (Docker Hub, GHCR, etc.). **Provenance matters**: pin known-good publishers and tags/digests rather than `:latest`, because you're running someone else's code as root-adjacent by default.
- **Volumes, networks, stacks** — volumes persist data outside the container lifecycle; user-defined networks isolate stacks from each other; a `compose.yml` declares the whole stack (services, volumes, networks) as code.

---

## 4. Install Docker

```bash
# On the Kali Linux host
sudo apt update && sudo apt -y install ca-certificates curl
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker "$USER"     # log out/in so group membership applies
docker run --rm hello-world         # verify the engine works
```

---

## 5. Portainer (management plane)

Portainer gives a UI over Docker now and Kubernetes later — easier stack management, visibility, and access control than the raw CLI.

```bash
docker volume create portainer_data
docker run -d \
  -p 9443:9443 \
  --name portainer --restart=always \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  portainer/portainer-ce:2.21.4
```

Then browse to `https://<HOST_IP>:9443` and create the admin user **immediately** (Portainer locks new-admin creation after a few minutes as an anti-takeover measure).

**Decisions:**
- **Community Edition** (free) is plenty for a home lab vs. Business.
- **Local Docker socket** here (single host); a Portainer **agent** is the path once there are multiple hosts/a cluster.
- Exposure is locked down to the lab network only — it is **not** published to the internet.

> ⚠️ Mounting `/var/run/docker.sock` gives Portainer full control of the Docker engine (root-equivalent). Keep it internal-only and access-controlled.

---

## 6. Self-hosted: Vaultwarden

Vaultwarden is a lightweight, open-source server compatible with Bitwarden clients/extensions/apps — so one self-hosted container syncs passwords and passkeys across every device on the network.

Deploy as a stack (`vaultwarden/compose.yml`):

```yaml
services:
  vaultwarden:
    image: vaultwarden/server:1.32.5
    container_name: vaultwarden
    restart: unless-stopped
    environment:
      DOMAIN: "https://<VAULT_DOMAIN>"
      SIGNUPS_ALLOWED: "false"        # invite-only after your account exists
      ADMIN_TOKEN: "${ADMIN_TOKEN}"   # from .env — never hardcode
    volumes:
      - vw-data:/data
    ports:
      - "127.0.0.1:8080:80"           # bind to localhost; reach via reverse proxy only
volumes:
  vw-data:
```

```bash
cd vaultwarden
cp ../.env.example .env        # then edit .env with a real ADMIN_TOKEN
docker compose up -d
```

**Exposure:** bound to `127.0.0.1` and served through a reverse proxy with TLS — never published raw. **Data touched:** the vault database and attachments in the `vw-data` volume (back this up; it holds all secrets).

---

## 7. Container security notes

The differentiator for the security track — practiced on every stack:

- **Image scanning** — scan before running:
  ```bash
  trivy image vaultwarden/server:1.32.5     # report CVEs by severity
  ```
- **Non-root / drop capabilities** — run as an unprivileged user and strip Linux capabilities where the image allows:
  ```yaml
  user: "1000:1000"
  cap_drop: ["ALL"]
  security_opt: ["no-new-privileges:true"]
  ```
- **Network segmentation** — put each stack on its own user-defined Docker network; expose only what must be reachable, keep databases `internal: true`.
- **Secrets** — keep them out of images and compose files via `.env` (git-ignored) or Docker secrets; rotate the Portainer/Vaultwarden admin tokens.
- **Logging** — ship container logs (`docker logs` / json-file or journald) somewhere they can be monitored; the goal is to forward them into the SIEM for container-level detection.

---

## 8. Kubernetes (in progress)

- **Distribution:** learning on **k3s** (lightweight, single-binary) — right-sized for a home lab vs. a full cluster.
- **Concepts as I reach them:** pods, deployments, services, namespaces.
- **Portainer fit:** once the cluster is up, Portainer manages it as a Kubernetes endpoint alongside Docker.

---

## 9. Lessons learned

| Issue | What happened | Fix / takeaway |
|---|---|---|
| Portainer launched fine; tried Passbolt next | Portainer's first container came up cleanly, but a second password-manager service (**Passbolt**) was harder to stand up — it needs a database, SMTP/GPG setup, and correct `APP_FULL_BASE_URL`, so it failed where Vaultwarden "just worked." | Chose **Vaultwarden** for the lab: single container, Bitwarden-compatible, far fewer moving parts. Noted Passbolt as a later, more involved stack to revisit. |

**What I'd do differently:** read each service's deployment docs (required databases, env vars, exposure model) *before* launching, and standardize on compose stacks committed to this repo.

---

## 10. Next steps

- Stand up the k3s cluster and attach it to Portainer.
- Add Trivy scanning to a pre-deploy checklist for every image.
- Forward container logs into the SIEM for monitoring.
- Harden Vaultwarden (fail2ban, backups, reverse-proxy TLS) and document the reverse-proxy config.
