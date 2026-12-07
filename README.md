<div align="center">

<img src="assets/banner.svg" alt="Axioma banner" width="100%">

# Axioma

**Your LaTeX projects. Your infrastructure.**

Write, compile and organize LaTeX documents on your own server. An open-source environment for academic writing, research and document management.

[![Release](https://img.shields.io/github/v/release/Paraelio/axioma?style=flat-square)](https://github.com/Paraelio/axioma/releases/latest)
[![License](https://img.shields.io/github/license/Paraelio/axioma?style=flat-square)](LICENSE)
![Docker](https://img.shields.io/badge/deployment-Docker-2496ED?style=flat-square)

[Getting started](#getting-started) · [Features](#features) · [Screenshots](#screenshots) · [Documentation](docs/REFERENCE.md)

<img src="assets/editor.png" alt="Axioma LaTeX editor with compiled PDF" width="100%">

</div>

## Overview

Axioma provides a browser-based environment for writing, organizing and compiling LaTeX documents on your own infrastructure. It is designed for students, researchers and academic teams who want to manage documents without relying on a hosted editing service.

Install Axioma once on a server and access it from a browser. LaTeX compilation takes place on the server, so users do not need a local TeX installation.

## Getting started

The published release supports Linux amd64 and requires Docker Engine and Docker Compose. The application image includes the LaTeX compilation environment.

1. Download the [compose.yaml for v1.0.0](https://github.com/Paraelio/axioma/releases/download/v1.0.0/compose.yaml) into a new directory.
2. Open a terminal in that directory and run:

```sh
docker compose up -d
```

3. Open `http://127.0.0.1:3000` on the host and register an account.
4. Create a workspace and a project, open `main.tex` and select **Compile PDF**.

The default configuration binds to localhost. For access from another device, configure `AXIOMA_BIND_ADDR` with the server's IP address or `0.0.0.0`. Use appropriate network access controls and HTTPS when exposing the service remotely.

The Compose setup generates database credentials and persists them alongside the database in named volumes. Preserve both `postgres_data` and `credentials` when recreating containers.

To stop the application without deleting its volumes:

```sh
docker compose down
```

## Features

| Feature | Description |
| --- | --- |
| LaTeX editor | Syntax highlighting, command completion, snippets and multi-file projects. |
| PDF preview | Compile documents, inspect error logs and retain the last successful PDF while correcting errors. |
| Project management | Workspaces, tags, archive, restore and fork projects. |
| Sharing | Reader, commenter or editor access, optionally with an expiration date. |
| Discussions | Comment on projects, files or individual lines and resolve discussions. |
| Version history | Save file versions with optional notes and restore earlier content. |
| Account management | Profiles, active sessions and workspace invitations. |
| Self-hosting | Deploy with Docker Compose and keep project data in your own PostgreSQL instance. |

Real-time simultaneous editing is not included in v1.0.0.

## Screenshots

### Organize your work

<p align="center">
  <img src="assets/dashboard.png" alt="Project dashboard" width="100%">
</p>

Manage projects, workspaces, tags and shared documents from a single dashboard.

### Light and dark themes

<p align="center">
  <img src="assets/editor-dark.png" alt="Dark editor" width="49%">
  <img src="assets/dashboard-dark.png" alt="Dark dashboard" width="49%">
</p>

### Accounts and workspaces

<p align="center">
  <img src="assets/login-screen.png" alt="Login screen" width="49%">
  <img src="assets/profile.png" alt="Account profile and sessions" width="49%">
</p>

Screenshots use fictional data from a disposable installation.

## Architecture

```mermaid
flowchart TD
    A[Web browser] --> B[Axioma server]
    B --> C[(PostgreSQL)]
    B --> D[latexmk / TeX Live]
    D --> B
```

| Layer | Technology |
| --- | --- |
| Frontend | HTML, CSS, TypeScript — no frontend framework |
| Backend | Bun, TypeScript, Express 5, Zod |
| Database | PostgreSQL |
| LaTeX compilation | latexmk, TeX Live |
| Deployment | Docker, Docker Compose |

## Development

Clone the repository and start a local build:

```sh
git clone https://github.com/Paraelio/axioma.git
cd axioma
docker compose -f docker-compose.yaml up -d --build
```

The development instance is available at `http://localhost:3000` by default.

For deployment, configuration, API and development instructions, see the [technical reference](docs/REFERENCE.md).

## Feedback and contributions

Report bugs or propose improvements through [GitHub Issues](https://github.com/Paraelio/axioma/issues).

## License

Axioma is distributed under the [GNU Affero General Public License v3.0 only (AGPL-3.0-only)](LICENSE).

---

<div align="center">

Developed by <a href="https://github.com/Paraelio">Paraelio</a>.

</div>
