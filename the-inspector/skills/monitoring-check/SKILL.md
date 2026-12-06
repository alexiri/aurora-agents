---
name: monitoring-check
use-it-when: "Use in every review, after the documentation check: whether this change needs a metric, an alert rule or a dashboard added or changed, how to find the ones that depend on what it touched, and how to report it."
---
A change can be correct and still leave the service unwatched: an alert that matches a name that no longer exists stays quiet for ever, and a new job that can fail has nobody listening. You check both directions: what the change **broke** in the monitoring, and what it **needs** from it.

How the team's monitoring is organised is in `standards-<service>`, section **Monitoring**: where the alert rules and dashboards are kept (a repository and path, a Grafana folder, or both), the data source, and the conventions (what every job or endpoint must have). The **Repositories** section names the monitoring repository if there is one.

## 1. Does this work touch monitoring?

Look at the diff for these, and write down the exact names, old and new:

- **Something monitoring reads was renamed or removed**: a metric name or label, a job or service name, a host group, an endpoint or port that is probed, a log message or log field that a rule matches, an exporter or its configuration.
- **Something new that can fail on its own**: a scheduled job, a service or container, an endpoint, a queue, a certificate, a disk or volume, a dependency on another system.
- **A change in what "normal" is**: a capacity or limit raised or lowered, a schedule moved, traffic sent somewhere else, a retry or timeout that changes how a failure shows up.
- **The monitoring itself**: an alert rule, a threshold, a dashboard, a contact point.

Also: the ticket asks for a metric, an alert or a dashboard; or the standards' conventions apply ("every sync job has an alert").

If none of this applies, the check is **not applicable**, with the reason in one line. Most small changes end here.

## 2. Find what depends on it

Search for the names from step 1 in both places the standards name.

**In the monitoring repository** (clone it read-only):

```sh
git grep -n -e '<old name>' -e '<new name>' -- <alerts path> <dashboards path>
```

**In Grafana**, when the grafana app is connected (the app's own skills show the calls):

- alert rules: `list_alert_rules`, then look for the names in each rule's queries and labels (`get_alert_rule` for one rule). For rules kept in Prometheus itself, `prometheus_rules`;
- dashboards: `search` for the dashboards in the folder the standards name, then `get_dashboard` and look in the panel queries;
- whether a metric exists at all: `prometheus_series` or `prometheus_metadata` for the name. A renamed metric that is merged and deployed should show under its new name; if the old one is still the only one, say so.

Stay in the folder and data source the standards name. You read; you never create, change, silence or delete anything in Grafana.

## 3. Decide

- **Met**: every rule and dashboard that used a changed name was updated (name the merge request or the rule), and every new thing that can fail has what the conventions require. Or the change added the alert itself: then check that its query uses names that exist, that it has the labels and the documentation the conventions ask for, and that the threshold comes from the ticket or a person's comment and not from nowhere.
- **Not met**: a rule or dashboard still queries a name the change removed or renamed (blocking: it will never fire, or will show nothing); a new thing that can fail has no alert where the conventions require one (blocking); a threshold was changed without a person's say-so where the standards call that a decision (blocking). Name the rule or the file and line, quote the query, and name the line of the change.
- **Worth a look** (a remark, not blocking): a change in what is normal that may make an existing threshold too tight or too loose. Give the rule, its threshold, and the new value from the change. Whether to move a threshold is a person's decision; you never propose a number.
- **Couldn't check**: the standards don't say where the alerts are; grafana isn't connected and the rules aren't in a repository; your account can't read the folder. Say which, and report what the repository search alone showed.

A new alert is a finding only against the conventions or the ticket. "It would be good to alert on this" with no convention behind it is a remark, once, and never blocking.

## 4. Agents' alert rules

NightManager may keep temporary alert rules of its own in a separate folder. They aren't the team's monitoring: don't count them as coverage for a new component, and don't report them as broken by a rename unless the standards say to.

## Saying it

Same as the documentation: the plain finding with the rule's name, the query, and the change that affects it. "The alert `MirrorSyncStale` in `alerts/sync.yaml:14` still selects `job=\"mirror-sync\"`. This change renames the job to `mirror-sync-nightly`, so after the merge the alert can't fire." Then what would close it.
