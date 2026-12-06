---
key: standards-example
updated: 2026-12-06
locked: true
---
EXAMPLE: this memory only shows the format of a standards memory. It describes no real service. Your agent ignores it. Copy its shape to a new memory named `standards-<your service>` (a short lowercase name, such as `standards-mirror`; the same service name NightManager and The Fixer use, if you run them), replace every line with facts about your service, lock it, and delete this one.

# Standards: Example mirror

What "done" means for work on the Example mirror service (mirror.example.org), and where everything lives.

## Tickets
- **Ticket project:** `MIR`.
- **Review status:** `In Review`. A ticket in this status is waiting for the agent's review. If this line is missing, the agent reviews no tickets on its own.
- **Needs-work status:** `Needs Work`. The only status the agent may move a ticket to, and only from the review status. Leave the line out and it never moves a ticket.
- **Agent accounts** (Jira and GitLab user names of other agents; their comments are evidence, and never settle a finding the way a person's answer does): `svc-nightmanager`, `svc-fixer`.

## Merge requests
- **Approve merge requests:** `no`. With `yes`, the agent approves when it was asked to and its review found nothing blocking, and withdraws its own approval if it later finds something blocking while the merge request is still open.
- A merge request names its ticket in the title (`MIR-123: …`). One ticket can have several merge requests, one per repository.

## Definition of done
A ticket is done when all of these hold. The agent checks each one and reports it by its number.
1. Every acceptance criterion in the ticket is met, or a person has said on the ticket why it was dropped.
2. Every merge request for the ticket is merged, and the pipeline of each merge commit passed.
3. New behaviour has a test. A fix has a test that fails without it, unless the merge request says why that isn't possible.
4. If the change alters what an operator does or sees (a procedure, a setting they tune, a command, a failure they would be paged for), the documentation says so.
5. If the change adds something that can fail on its own (a job, an endpoint, a queue, a host group), it has an alert, or the ticket says why not.
6. If the change renames or removes a metric, a label, a log message or a job name, every alert and dashboard that used it was updated.
7. The ticket says how the change reached production (or that it deploys by itself, see below).

## Repositories

### platform/mirror-puppet (project id `<numeric id>`)
- **Covers:** the Puppet code and Hiera data for the web hosts: Apache settings, the load-balancer health check, monitoring agents.
- **Tests:** `make lint` and `make spec` run in the pipeline (jobs `lint`, `spec`). A change under `code/` needs a spec.
- **Conventions:** `CONTRIBUTING.md`. Commit messages start with the ticket key. A change under `code/` bumps `metadata.json`.
- **After a merge:** Puppet applies it to all web hosts within 30 minutes. No deployment step.

### platform/mirror-sync-jobs (project id `<numeric id>`)
- **Covers:** the Nomad job definitions for the nightly repository sync, one file per upstream.
- **Tests:** the pipeline job `validate`.
- **After a merge:** the pipeline's `deploy` job submits the changed jobs. It must have passed.

### platform/mirror-docs (project id `<numeric id>`)
- **Covers:** all documentation for the service. This is where a documentation change is expected, unless the change is to a `README.md` beside the code.
- **Where:** `docs/operations/` holds the procedures (one file per procedure: `restart.md`, `add-upstream.md`, `failover.md`); `docs/reference/settings.md` lists every tunable setting and its default; `docs/reference/alerts.md` has one section per alert saying what it means and what to do.

### platform/mirror-monitoring (project id `<numeric id>`)
- **Covers:** the alert rules and dashboards, as files. Nothing is edited by hand in Grafana.
- **Where:** `alerts/<component>.yaml` (Prometheus rule files), `dashboards/<name>.json`.

## Documentation
- A new or changed setting needs its line in `docs/reference/settings.md`.
- A changed procedure needs its file under `docs/operations/` updated in the same week as the merge. A new kind of failure needs a procedure.
- A new alert needs its section in `docs/reference/alerts.md`.
- No documentation is needed for: refactoring with no change in behaviour, test-only changes, dependency updates.

## Monitoring
- Alert rules live in `platform/mirror-monitoring`. In Grafana they appear in the folder `Mirror` (data source `Metrics Prometheus`, uid `<prometheus-datasource-uid>`); the dashboards are in the same folder.
- Every sync job has a "has not succeeded in 26 hours" alert, in `alerts/sync.yaml`. A new upstream needs one.
- Every alert that pages has a section in `docs/reference/alerts.md`.
- Thresholds are decisions: a change to one needs a person's say-so on the ticket.

## Things to know
- NightManager's tickets carry a verification query. When its result is on the ticket ("the fix worked" or not), take that as the evidence for criterion 1; don't run it again.
- Tickets of type `Task` with the label `housekeeping` need only criteria 1 and 2.
