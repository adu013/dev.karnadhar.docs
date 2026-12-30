# Quickstart

Get your first cloud stack running with Karnadhar in a few minutes.

## Prerequisites

* **Go 1.25+** installed if building or installing via `go install`
* **Cloud credentials** configured in your shell (`aws configure` or environment variables)

## 1. Install the CLI and AWS Plugin

Install the core binary and fetch the standalone AWS provider plugin:

```bash
go install github.com/adu013/karnadhar@latest
karnadhar plugin install aws
karnadhar plugin list
```

## 2. Initialize a Project

Create a fresh folder and scaffold `config.yaml`, a starter manifest, `.gitignore`, and `AGENTS.md`:

```bash
mkdir cloud-demo && cd cloud-demo
karnadhar init --region ap-southeast-2
```

Pass `--local` during `init` if you prefer storing CSV audit logs in `./migrations/` instead of S3.

## 3. Declare Your Resources (`stack.kd.yaml`)

Define resources as flat YAML documents separated by `---`, linking outputs with `${Kind.name.field}`:

```yaml
kind: VPC
name: web-vpc
spec:
  cidrBlock: 10.10.0.0/16
---
kind: Subnet
name: web-subnet
spec:
  vpcId: "\${VPC.web-vpc.id}"
  cidrBlock: 10.10.1.0/24
```
## 4. Preview Live Cloud Diffs

Compare your desired YAML manifests against real AWS APIs without making changes:

```bash
karnadhar plan
```

## 5. Generate a Reviewable Plan & Apply

Create a timestamped `<UTC>-plan.csv` file for pull-request review, then apply changes in topological dependency order:

```bash
karnadhar makemigrations
karnadhar migrate
```

Every apply writes `<UTC>-update.csv`, `<UTC>-state.csv`, and appends a SHA-256 checksum record to `applied.csv`.

## 6. Inspect Status & Drift

View your applied migration history offline, or compare manifests against live cloud resources:

```bash
karnadhar status
karnadhar drift
```

## 7. Tear Down Resources

Destroy managed resources in safe reverse dependency order (skipping any resource marked with `lifecycle.preventDestroy: true` and its upstream dependencies):

```bash
karnadhar destroy
```
