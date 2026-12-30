# 47powers

**English** · [简体中文](README.cn.md)

A personal collection of reusable AI agent skills. New skills will be added here over time as repeatable workflows are extracted and refined.

## Repository Structure

Each skill is self-contained under `skills/<skill-name>/` with `SKILL.md` as its entry point:

```text
47powers/
├── LICENSE
├── README.md
├── README.cn.md
└── skills/
    └── <skill-name>/
        ├── SKILL.md           # Required: YAML frontmatter and skill instructions
        ├── agents/            # Optional: agent-specific metadata (e.g., openai.yaml)
        ├── references/        # Optional: schemas, examples, and reference docs
        └── scripts/           # Optional: helper scripts or bundled assets
```

## Available Skills

| Skill | Path | Invocation | Description |
| --- | --- | --- | --- |
| `cross-verify` | [`skills/cross-verify/SKILL.md`](skills/cross-verify/SKILL.md) | Explicit only | Verify a completed task with a fresh, independent agent using a cross-provider model and structured acceptance criteria. Includes [`references/delegation-template.md`](skills/cross-verify/references/delegation-template.md) and [`references/verification-report-format.md`](skills/cross-verify/references/verification-report-format.md). |
| `interrogate` | [`skills/interrogate/SKILL.md`](skills/interrogate/SKILL.md) | Explicit only | Adversarial multi-agent review that tries to break a change or design, keeping only findings proven by real execution. |
| `principle-prove-it-works` | [`skills/principle-prove-it-works/SKILL.md`](skills/principle-prove-it-works/SKILL.md) | Explicit only | Verify outputs directly against real artifacts (running the feature, reading actual values, inspecting diffs) before declaring done. |
| `product-intel` | [`skills/product-intel/SKILL.md`](skills/product-intel/SKILL.md) | Auto / Explicit | Collect, enrich, and verify cross-category product data: build product catalogs, extract technical specifications from primary sources, map gear compatibility, verify pricing evidence, and deliver traceable Excel or JSON datasets. Includes [`references/records.md`](skills/product-intel/references/records.md) and [`agents/openai.yaml`](skills/product-intel/agents/openai.yaml). |
| `show-me-your-work` | [`skills/show-me-your-work/SKILL.md`](skills/show-me-your-work/SKILL.md) | Explicit only | Maintain a reviewable append-only TSV decision trail (`decisions.tsv`) with transcript audit for long-running or unattended work. Includes [`references/decision-log-template.tsv`](skills/show-me-your-work/references/decision-log-template.tsv) and [`scripts/log.sh`](skills/show-me-your-work/scripts/log.sh). |
| `swarm` | [`skills/swarm/SKILL.md`](skills/swarm/SKILL.md) | Explicit only | Fan out N parallel workers, drain them, and return a single consolidated report for parallel coverage, races, or exploration. |
| `upstream-craft` | [`skills/upstream-craft/SKILL.md`](skills/upstream-craft/SKILL.md) | Auto / Explicit | Find contribution opportunities, triage issues, reproduce bugs locally, plan and test focused fixes, and prepare pull requests and follow up on reviews. Includes [Orca contribution notes](skills/upstream-craft/references/orca.md). |

## Usage

1. Clone this repository locally:

   ```bash
   git clone https://github.com/Zzzx4Young/47powers.git
   ```

2. Copy or symlink any skill directory into your agent's skills directory (project-level or user-level).

   **Copy a skill into a project or user skills directory:**

   ```bash
   # Project-level shared skills directory
   mkdir -p /path/to/your-project/.agents/skills
   cp -r /path/to/47powers/skills/product-intel /path/to/your-project/.agents/skills/

   # Or user-level skills directory (adjust to your agent's path)
   mkdir -p ~/.agents/skills
   cp -r /path/to/47powers/skills/product-intel ~/.agents/skills/
   ```

   **Or symlink a skill to stay in sync with updates:**

   ```bash
   ln -s /path/to/47powers/skills/product-intel ~/.agents/skills/product-intel
   ```

   Common agent skills directories include `<project>/.agents/skills/`, `~/.agents/skills/`, `~/.codex/skills/`, `~/.claude/skills/`, and `~/.gemini/config/skills/`—use whichever path your agent reads.

## Adding a New Skill

When adding a new skill to this repository:

1. **Naming & layout**: Create `skills/<skill-name>/` using lowercase kebab-case matching the `name` field in `SKILL.md`.
2. **Required entry file**: Add `skills/<skill-name>/SKILL.md` with valid YAML frontmatter (`name` and a clear, trigger-oriented `description`) followed by actionable instructions.
3. **Self-contained assets**: Place any companion files inside the same skill folder (`references/`, `agents/`, `scripts/`, etc.) and link to them via relative paths. Avoid hardcoding paths to external projects.
4. **Update documentation**: Add the new skill to the **Available Skills** table in both [README.md](README.md) and [README.cn.md](README.cn.md).

## License

This repository is licensed under the [Apache License 2.0](LICENSE).
