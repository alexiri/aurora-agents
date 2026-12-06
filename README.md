# Aurora agents

Ready-made agents for [Aurora](https://github.com/alexiri/aurora), kept as **template sources**: one directory per template, packaged and published by CI. The format is described in Aurora's `docs/25-agent-templates.md`.

## Templates

| Template | What it does |
|----------|--------------|
| [nightmanager](nightmanager/) | Watches one service at a time through Grafana (Prometheus and OpenSearch), writes evidence-based situation reports, files Jira tickets for actionable findings, and keeps small, tidy notes about each service. |
| [the-fixer](the-fixer/) | Takes tickets a triager has marked ready (typically NightManager's), makes the fix in your configuration repositories and opens a draft merge request. Built to work with NightManager: they share Jira labels and a verification handshake. |
| [the-inspector](the-inspector/) | Reviews merge requests when asked on GitLab, and Jira tickets in review on a schedule, against your team's written standards: does the change do what the ticket asked, is the code sound, were the documentation and procedures updated, does the monitoring still fit. Comments a verdict with evidence; fixes nothing. |

## Using the templates

An instance admin adds this repository as a template source in Aurora (`https://github.com/alexiri/aurora-agents`), reviews each version, and approves it. People then create the agent from the workspace's template gallery. Each template's own README says what it needs and how to set it up.

## Working on a template

```sh
aurora template check .            # the whole repository: every problem, with a path
aurora template pack nightmanager  # the package CI would publish, and its content hash
```

To publish a new version, raise `version` in `<template>/template.yaml` and merge: CI packs the template and creates the release `<id>-v<version>`. A published version is never replaced; changing a template means raising its version. Add release notes in `<template>/CHANGELOG.md`.

## Layout

```
aurora-templates.yaml             the repository manifest (where packages are published)
nightmanager/, the-fixer/, the-inspector/   one directory per template, named by its id
  README.md  template.yaml  agent.yaml  instructions.md  avatar.png
  memory/  skills/  automations/
.github/workflows/aurora-templates.yml   check on every push, publish on merge to main
.github/aurora-publish.sh                the publish job's logic
```

## License

GPL-3.0, see [LICENSE](LICENSE).
