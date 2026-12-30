# Karnadhar Documentation

**Declarative YAML orchestration backed by live cloud truth and CSV audit ledgers.**

Karnadhar (`kd`) is a lightweight, open-source Infrastructure-as-Code CLI written in Go. Declare cloud resources in flat `.kd.yaml` files, preview diffs directly against live cloud APIs, and record every change in plain-text CSV audit ledgers.

## Quick Install

1. **Install the core CLI (`v0.24.0+`):**
   ```bash
   go install github.com/adu013/karnadhar@latest
   ```

2. **Install the AWS provider plugin:**
   ```bash
   karnadhar plugin install aws
   ```

3. **Scaffold a project and preview live diffs:**
   ```bash
   mkdir my-infra && cd my-infra
   karnadhar init --region ap-south-1
   karnadhar plan
   ```

## Core Guides

* **[Quickstart](quickstart.md):** Full lifecycle walkthrough (`init`, `plan`, `makemigrations`, `migrate`, `drift`, `destroy`).
* **[AI-Native Workflows](ai-workflows.md):** Using `AGENTS.md` and `.cursorrules` with Cursor, Claude Code, and Copilot.
* **[State & CSV Audit Ledgers](state-and-audits.md):** Zero-config S3 state hardening, atomic locking, and CSV audit logs.
* **[CLI & AWS Resource Reference](cli.md):** Complete command reference and supported AWS resource kinds.
