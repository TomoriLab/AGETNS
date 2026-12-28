# AGETNS

[AGENTS.md](AGENTS.md) is TomoriLab’s shared instruction file for coding agents. It tells an agent which policies to read, how to verify them, and when to ask for permission. The detailed policies live in [TomoriLab/skills](https://github.com/TomoriLab/skills).

For example, an agent investigating a regression reads the safety and change policies before editing. It loads the commit policy only when preparing a commit message or making a commit. Preparing a message does not authorize a commit.

## Install the policies

Install [skill-lookup](https://github.com/TomoriLab/skill-lookup#install) 0.3.0 or later and make sure the agent can run it. Review the [policy files](https://github.com/TomoriLab/skills/tree/main/skills) before installing them. The commands below pin each policy to the Git revision fetched at installation.

**Bash or Zsh**

```sh
repo=https://github.com/TomoriLab/skills.git
for name in safety response-policy ko-writing-core change-workflow agy-acp commit-policy; do
    skill-lookup install "$repo" --ref main --path "skills/$name" --pin || break
done
```

**PowerShell**

```powershell
$repo = 'https://github.com/TomoriLab/skills.git'
foreach ($name in 'safety', 'response-policy', 'ko-writing-core', 'change-workflow', 'agy-acp', 'commit-policy') {
    skill-lookup install $repo --ref main --path "skills/$name" --pin
    if ($LASTEXITCODE -ne 0) { break }
}
```

Verify all six policies before enabling the instructions.

```sh
skill-lookup verify safety response-policy ko-writing-core change-workflow agy-acp commit-policy
```

## Use AGENTS.md

Copy [AGENTS.md](AGENTS.md) to the root of a project or to the global instruction file supported by your agent. If the destination already exists, review the differences and merge the relevant sections. Keep project-specific rules in place.

The agent verifies the pinned source, skill path and SHA-256 digest before using a policy. A matching name alone is insufficient. If the safety policy cannot be verified or read in full, the agent stops. If another required policy is unavailable, only the affected workflow pauses.

| Policy | When it applies |
| --- | --- |
| `safety` | Before every task, including read-only work |
| `change-workflow` | Before edits, regression investigations or drafting artifacts |
| `agy-acp` | Before any Antigravity CLI use, including diagnostics. Only `agy acp` is allowed. |
| `commit-policy` | Before drafting or revising commit messages, committing or amending |
| `response-policy` | Before research, analysis or writing a final reply or document |
| `ko-writing-core` | For Korean prose. The optional `ko-writing` alias must return the same content. |

## Maintain the installation

The instruction file and the installed policies have separate update cycles. Review changes to [AGENTS.md](AGENTS.md) before updating a local copy. For a pinned policy, review its upstream changes first, then [update and verify that policy](https://github.com/TomoriLab/skills#update-a-reviewed-policy).

## License

[MIT](LICENSE)
