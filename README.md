# sup-learn

A Claude Code skill for building, training, evaluating, and iterating on supervised machine learning and deep learning models.

## What it does

When triggered, the skill guides Claude through the full modeling lifecycle:

- **Design Questions** — understand the data, task, and future reuse needs before writing code
- **Data Exploration** — check dimensions, missing values, label distribution, imbalance, and validation strategy
- **Project Structure** — organize experiments and trials so runs are never lost and always comparable
- **Model Design** — start simple, warn proactively about overfitting risk
- **Checkpointing & Training Recovery** — persist state so training can always be resumed
- **Verification** — test submodules after external interface changes, not after every edit
- **Training Routine** — data prep → train/validate → evaluate → visualize → report & next step

`SKILL.md` is intentionally task-agnostic and tool-agnostic. It covers the principles and workflow common to all supervised ML/DL work, without prescribing specific frameworks, architectures, or task types. This keeps the skill useful as the field evolves — new techniques, libraries, and paradigms fit naturally within the same structure rather than requiring rewrites.

## Installation

Copy the `sup-learn/` folder into your Claude Code skills directory:

```bash
cp -r sup-learn/ /path/to/your/skills/
```

The skills directory is typically `~/.claude/skills/` or wherever your Claude Code instance loads skills from. After copying, the skill is available immediately.

## Triggering

The skill triggers on supervised ML/DL tasks: classification, regression, forecasting, model training, hyperparameter tuning, overfitting debugging, experiment tracking, and review of existing model code or notebooks.

## Structure

```
sup-learn/
├── SKILL.md       ← skill instructions loaded by Claude
└── README.md      ← this file
```

## Future Extensions

The root `SKILL.md` is designed to stay general. Domain-specific guidance can be added as reference files under `references/` without touching the core skill:

```
references/
├── classification.md
├── regression.md
├── tabular.md
├── time-series.md
└── ...
```

Each reference file should cover only what differs from the general workflow — specific metrics, validation strategies, architecture starting points, or handling strategies unique to that task type. The root skill routes to the relevant file when the task type is known.

Contributions of domain-specific reference files are welcome.
