# 👋 Hi, I’m Vojta Biberle

Senior software engineer and system architect focused on **backend platforms**,  
**schema-driven systems**, and **AI developer tooling**.

I build tools I want to use myself — mostly **CLI-first**, reproducible, and designed
to survive long-term evolution.

---

## 🚀 Featured Projects

### 🔹 AgentBox
**Run AI coding agents in isolated containers with access only to your workspace**

- Docker-based isolation — agents can't touch your host system
- Git worktrees, tmux/byobu, SSH-friendly
- CLI-first workflow, designed for Claude Code and similar agents
- Focus on safety, reproducibility, and developer experience

➡️ https://github.com/vojtabiberle/agentbox

---

### 🔹 ccbot (heavily modified fork)
**Telegram ↔ tmux bridge for Claude Code: 1 topic = 1 window = 1 session**

A substantially rewritten fork driven by daily use — not a cosmetic diff.

- Telegram bot as the interface for Claude Code sessions
- Each conversation topic maps to a tmux window and agent session
- Cleaner internal structure, more predictable agent workflows
- Practical fixes over experimental features

➡️ https://github.com/vojtabiberle/ccbot

---

## 🧪 Other Projects

### 🔹 BareAPI
**Schema-driven JSON API platform (Symfony + PostgreSQL)**

BareAPI explores **schema-first APIs**, **versioned JSON objects**, and
**long-term data evolution**.

It originated as an R&D effort around schema-driven metastores and grew into
a functional platform.

Maintained, but not my primary focus.

➡️ https://github.com/vojtabiberle/bareapi

### 🔹 Taskfile
**Simple task runner in Bash for all projects around the world**

A minimal, portable task runner — just Bash, no dependencies. Define project tasks in a `Taskfile` and run them anywhere.

➡️ https://github.com/vojtabiberle/Taskfile

### 🔹 maker
**Bunch of tools for easy Docker development**

Makefile-based tooling for local Docker workflows — spin up, tear down, and manage dev environments without friction.

➡️ https://github.com/vojtabiberle/maker

### 🔹 docker-images
**Opinionated Docker images built the way I use Docker**

Alpine-based images for PHP/Apache, MariaDB, Laravel, and more — small, predictable, and production-oriented.

➡️ https://github.com/vojtabiberle/docker-images

### 🔹 git-wt
**Git worktree helper — create, navigate, and manage worktrees from a single command**

A Bash utility that wraps `git worktree` with automatic directory switching, configurable setup commands, and smart branch detection. One command to create a worktree and cd into it.

➡️ https://github.com/vojtabiberle/git-wt

### 🔹 web-archive-downloader
**Download snapshots from the Wayback Machine**

➡️ https://github.com/vojtabiberle/web-archive-downloader

---

## 🧠 What I Care About

- Schema-first design & explicit contracts
- Evolvable data models
- CLI-first developer experience
- Reproducibility over click-ops
- Practical AI tooling (not hype)
- Self-hosting & homelab (Proxmox, Docker, GitOps)
- Open-source with long-term vision

---

## 🛠️ Tech Stack

**Languages**
- PHP, Go, Bash, TypeScript, Python

**Backend & Data**
- Symfony, Doctrine
- PostgreSQL, Snowflake, BigQuery
- JSON Schema, migrations, validation

**DevOps & Infra**
- Docker, Compose, GitHub Actions
- Proxmox, self-hosting, GitOps
- Reverse proxies, VPNs

---

## 📌 Current Focus

- **AgentBox** — safe, containerized execution for AI coding agents
- **ccbot** — Telegram-driven interface for Claude Code sessions
- MCP tooling & agent orchestration
- Proxmox homelab — self-hosted infra for dev and AI workloads
- Schema evolution & CLI developer ergonomics

---

## 📫 Contact & Links

- 🌐 Website: https://vojta.biberle.cz
- 🐙 GitHub: https://github.com/vojtabiberle
- 🦊 GitLab: https://gitlab.com/vojtabiberle

PRs and discussions welcome — especially around DX, tooling, and architecture.

---

## ⚠️ Notes

These are real-world tools, not tutorials. Some projects are experimental or evolving.

