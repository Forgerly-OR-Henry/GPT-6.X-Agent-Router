# GPT-6.X Agent Router

A Codex skill for routing GPT-6-series agent work.

Skill versions use `<Sol major>.<Sol minor>.<Astra minor>`. Sol is the recommended parent and the default worker. Astra handles specific difficult problems.

| Skill version | Sol | Astra | GitHub release |
| --- | --- | --- | --- |
| [6.2.3](6.2.3/README.md) | GPT-6.2 Sol | GPT-6.3 Astra | [v6.2.3](https://github.com/Forgerly-OR-Henry/GPT-6.X-Agent-Router/releases/tag/v6.2.3) |
| [6.2.2](6.2.2/README.md) | GPT-6.2 Sol | GPT-6.2 Astra | [v6.2.2](https://github.com/Forgerly-OR-Henry/GPT-6.X-Agent-Router/releases/tag/v6.2.2) |
| [6.1.0](6.1.0/README.md) | GPT-6.1 Sol | GPT-6 Astra (6.0) | [v6.1.0](https://github.com/Forgerly-OR-Henry/GPT-6.X-Agent-Router/releases/tag/v6.1.0) |

Each version README includes instructions for installing from source. The global prompt and task progress workflow are separate from the installable skill. Browse the global prompt for [6.2.3](6.2.3/global-prompt/global-AGENTS.md), [6.2.2](6.2.2/global-prompt/global-AGENTS.md), or [6.1.0](6.1.0/global-prompt/global-AGENTS.md).

## Download with Codex

Copy one of these prompts into Codex to download a published release. Each uses the release that GitHub marks as latest. To download a specific release, replace `latest` on the `Release` line with its GitHub tag, such as `v6.2.2`.

### Global prompt + Skill

```text
Use the releases at https://github.com/Forgerly-OR-Henry/GPT-6.X-Agent-Router/releases
Release: latest

Use the release GitHub marks as latest, or the exact tag above if specified.
Download the attached ZIP ending in -full.zip to my current workspace.
Tell me the release tag and the full path to the ZIP. If the attachment is missing, report that.
Do not install the package or change my Codex configuration.
```

### Global prompt only

```text
Use the releases at https://github.com/Forgerly-OR-Henry/GPT-6.X-Agent-Router/releases
Release: latest

Use the release GitHub marks as latest, or the exact tag above if specified.
Download the attached ZIP ending in -global-prompt.zip to my current workspace.
Tell me the release tag and the full path to the ZIP. If the attachment is missing, report that.
Do not install the package or change my Codex configuration.
```

### Skill only

```text
Use the releases at https://github.com/Forgerly-OR-Henry/GPT-6.X-Agent-Router/releases
Release: latest

Use the release GitHub marks as latest, or the exact tag above if specified.
Download the attached ZIP ending in -skill.zip to my current workspace.
Tell me the release tag and the full path to the ZIP. If the attachment is missing, report that.
Do not install the package or change my Codex configuration.
```

## Install from a release

Extract the ZIP to a temporary folder first. Use your Codex home directory (`$CODEX_HOME`, or `~/.codex` when unset) as the base for the copy paths below.

- **Global prompt only:** Copy or merge `AGENTS.md` and `instructions/task-progress.md`, keeping that directory layout. Review existing files first and preserve any local rules or preferences you want to keep. The release files omit personal preferences. If you use `AGENTS.override.md`, review it too, as it takes precedence over `AGENTS.md`.
- **Skill only:** Copy `skills/gpt-6-x-agent-router/` into the Codex home `skills/` directory. This package does not change your global prompt.
- **Global prompt + Skill:** Follow both sets of steps for the components included in the ZIP.

All versions use the same skill identifier, `gpt-6-x-agent-router`. Install one version per location. Start a new Codex session to use the updated instructions.
