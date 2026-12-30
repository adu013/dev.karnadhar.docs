# CLI Reference

Karnadhar exposes the `karnadhar` command-line binary (`v0.24.0+`) along with global flags that work across any cloud provider plugin.

## Global Flags

* **`--local`:** Store CSV audit logs and `.lock` files inside `./migrations/` instead of remote object storage.
* **`--live`:** Query live cloud APIs during `karnadhar status` checks.
* **`--version` / `-v`:** Print the installed CLI version.
* **`--help` / `-h`:** Display command usage help.

## Core Commands

### `karnadhar init`
Scaffold a new project (`config.yaml`, starter `.kd.yaml`, `.gitignore`, and `AGENTS.md`).

```bash
karnadhar init --region ap-south-1 --env prod --cursor
```

* `--project <name>`: Set the project identifier in `config.yaml`.
* `--env <name>`: Set the target environment (e.g., `dev`, `staging`, `prod`).
* `--region <region>`: Set the cloud region.
* `--template <name>` / `-t`: Choose a starter stack template.
* `--local`: Configure `backend: local` in `config.yaml`.
* `--cursor`: Also generate `.cursorrules` for Cursor.
* `--force` / `-f`: Overwrite existing scaffolded files.

### `karnadhar plugin`
Install or list external cloud provider plugin binaries in `~/.karnadhar/plugins/`.

```bash
karnadhar plugin install aws
karnadhar plugin list
```

### `karnadhar plan`
Preview pending infrastructure additions, updates, and deletions against live cloud state without mutating resources.

```bash
karnadhar plan
```
### `karnadhar makemigrations`
Create a pending plan file (`<UTC>-plan.csv`) so your team can review proposed operations before any cloud resources change.

```bash
karnadhar makemigrations
```

### `karnadhar migrate`
Execute pending infrastructure changes in dependency order and write timestamped CSV audit logs.

```bash
karnadhar migrate
```

### `karnadhar status`
Display previously applied migration batches and checksums from `applied.csv` (add `--live` to verify live state).

```bash
karnadhar status
karnadhar status --live
```

### `karnadhar drift`
Check declared YAML manifests and stored state against live cloud APIs, returning exit code `2` when drift exists.

```bash
karnadhar drift
```

### `karnadhar adopt`
Import an existing cloud resource into a YAML file and record the adoption in your state ledger.

```bash
karnadhar adopt VPC main-net vpc-0123456789abcdef0 --out network.kd.yaml
```

### `karnadhar destroy`
Remove managed cloud resources in reverse dependency order while respecting `lifecycle.preventDestroy: true`.

```bash
karnadhar destroy
```

### `karnadhar unlock`
Clear a leftover `.lock` object from remote object storage or your local migrations folder.

```bash
karnadhar unlock
```
