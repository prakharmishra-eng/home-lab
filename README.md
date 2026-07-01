# Home Lab

A reproducible, version-controlled home lab for local AI, software development, automation, and self-hosted infrastructure.

The goal of this repository is to make the entire environment reproducible. Given a fresh machine, Docker, Git, and this repository, the infrastructure should be rebuildable with minimal manual configuration.

---

## Objectives

* Infrastructure as Code (IaC)
* Reproducible Docker deployments
* Version-controlled configuration
* Separation of development and production environments
* Modular, scalable architecture

---

# System Architecture

## Ashoka

**Role:** Development Workstation

Primary responsibilities:

* Software development
* Local AI inference (Ollama)
* Programming and debugging
* Docker stack development and testing
* Engineering, simulation, and research workloads

---

## Chanakya

**Role:** Home Server

Primary responsibilities:

* 24/7 services
* Automation (n8n)
* Monitoring
* Databases
* Self-hosted applications
* Backup services

---

# Repository Structure

```text
home-lab/
├── ai/
├── automation/
├── backups/
├── compose/
├── configs/
├── docs/
├── env/
├── infrastructure/
├── scripts/
└── services/
```

## Directory Overview

### `ai/`

Prompt templates, agent configurations, Open WebUI exports, and AI-related assets.

### `automation/`

Workflow definitions and automation assets (for example, n8n exports).

### `backups/`

Backup scripts, metadata, and documentation.

### `compose/`

Machine-specific Docker Compose entry points.

Example:

* `compose/ashoka`
* `compose/chanakya`

### `configs/`

Configuration files shared across services.

### `docs/`

Project documentation and design notes.

### `env/`

Environment variable templates (`*.env.example`).

Actual `.env` files are intentionally excluded from version control.

### `infrastructure/`

Shared infrastructure components such as networking, reverse proxy configuration, and monitoring.

### `scripts/`

Helper scripts for deployment, maintenance, and administration.

### `services/`

Individual service definitions.

Each service should be self-contained and maintain its own Docker Compose configuration where appropriate.

Examples:

* Open WebUI
* Portainer
* Uptime Kuma
* PostgreSQL
* Redis
* Qdrant

---

# Design Principles

* Prefer Docker Compose over manual installation.
* Keep services modular and independent.
* Commit configuration, never secrets.
* Document infrastructure decisions.
* Treat Git as the single source of truth.

---

# Deployment Philosophy

Development happens on **Ashoka**.

Stable infrastructure is deployed to **Chanakya**.

Services should be portable between machines with minimal changes.

---

# Project Status

This repository is under active development and will evolve alongside the Home Lab infrastructure.

