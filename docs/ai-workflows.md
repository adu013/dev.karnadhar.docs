# AI-Native Workflows

Karnadhar is designed from the ground up to pair seamlessly with AI coding editors—including **Cursor**, **Claude Code**, **GitHub Copilot**, and **Windsurf**.

Because Karnadhar uses **flat, predictable YAML** rather than a proprietary DSL, AI agents generate valid infrastructure manifests on the first try without hallucinating block syntax or module wrappers.

---

## Automatic `AGENTS.md` Scaffolding

Every time you initialize a new project with `karnadhar init`, Karnadhar automatically generates an **`AGENTS.md`** file in your project root:

```bash
karnadhar init --region ap-southeast-2
```

`AGENTS.md` gives your AI coding assistant:

* Exact YAML schema rules (`kind`, `name`, `spec`, `lifecycle.preventDestroy`)
* Cross-resource reference syntax (`"${Kind.name.field}"`)
* Safe execution guardrails (`karnadhar plan` and `karnadhar makemigrations` before `karnadhar migrate`)
* A complete list of supported AWS resource kinds and required fields

---

## Cursor Rules (`--cursor`)

If you use **Cursor**, pass `--cursor` during `init` to also generate `.cursorrules` at the root of your repository:

```bash
karnadhar init --region ap-southeast-2 --cursor
```

Cursor automatically loads `.cursorrules` on every prompt so you can ask in plain English:

> *"Add an Application Load Balancer in front of my EC2 instance with a health-checked target group and HTTP listener on port 80."*

---

## Recommended AI Prompting Loop

1. **Describe your stack in natural language** inside Cursor or Claude Code.
2. **Preview the diff** with `karnadhar plan` to verify every resource against live AWS APIs.
3. **Generate a reviewable migration plan** with `karnadhar makemigrations` (`<UTC>-plan.csv`) before applying changes.
4. **Apply safely** with `karnadhar migrate`, recording every resource ID and SHA-256 checksum in your CSV audit ledger.
