# AI Skills Tasks

Install and update agent skills in a project using the GitHub CLI.

**Prerequisites:** [GitHub CLI](https://cli.github.com/) (`gh`) with the `gh skill` command available.

| Name               | Description                    | Alias               |
| ------------------ | ------------------------------ | ------------------- |
| `skill:install`    | Install new skill using GH CLI | `skills:install`    |
| `skill:update`     | Update all skills              | `skills:update`     |
| `skill:update:all` | Update all skills              | `skills:update:all` |

## Choose the install directory

`skill:install` installs into `.github/skills` by default. Arguments after the task name are passed to `gh skill install`, so add `--dir` to install somewhere else, for example for Claude Code:

```sh
mise run skill:install github/awesome-copilot documentation-writer
mise run skill:install github/awesome-copilot documentation-writer --dir=.claude/skills
```

`--agent` and `--scope` have no effect with this task, because `gh` ignores them when `--dir` is set.
