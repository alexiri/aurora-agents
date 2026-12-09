## 1.5.3

- The ticketing skill shows the exact command for a ticket comment, next to the one for filing a ticket: convert with `md2jira --comment-json` and send the file with `--body @comment.json`. An agent that improvised `body=@comment.json` posted the JSON itself (`{"body": "NightManager: …"}`) as the comment. Newer Aurora releases also refuse that form with a message saying how to send it. Nothing to do by hand; a comment already posted that way can be edited or deleted on the ticket.

## 1.5.2

- A tripwire wake-up follows the same comment rule as a run: it comments on the ticket only on a change of state (the problem back after the agent's last comment said it was gone or fixed, a size an order of magnitude different, or a new cause or impact), as a short delta. A wake-up that shows the same picture as the agent's last comment goes in its registry, memory and reply, not on the ticket.

## 1.5.1

- Fewer, shorter comments on existing tickets. The agent comments again only on a change of state since its last comment: the problem's size by an order of magnitude (or it appears or disappears), its cause, its impact on users, the proposed fix, or the fix's deployment status. The same picture with new numbers goes in its service memory and the situation report, not on the ticket. A ticket a person owns and is working gets a comment only with evidence that could change their next decision. Every comment is a delta: what changed, the few values that changed, and a pointer to the earlier comment instead of restating it. After commenting on a person's ticket, the agent notes in its memory what would justify the next comment there.

## 1.5.0

- Tripwires can watch log lines as well as metrics: a count (or the sum, average, max or min of one field) of the documents that match one Lucene query over a window of 5 to 60 minutes. The agent uses a metric when a metric shows the problem and logs when the evidence is log lines; it takes the query from its own evidence, prefers `gt` on error counts, and uses `lt` only when the logs going quiet is the failure, because an `lt` count fires when nothing is logged. A wake-up from a log tripwire looks at the same query first, in one-minute buckets.
- Log tripwires need grafana 1.9.0 or later and the OpenSearch data source uid in the operator memory's "Alerts" section (the example memory shows the line). Each one costs one aggregation over its window per evaluation. Baselines can now be log counts too.

## 1.4.2

- The tripwire setup in the README names every setting of Grafana's webhook contact point, in the order of Grafana's form. It names **Max Alerts** as 10 and says what that does, and says **Disable resolved message** is on. It says plainly that the contact point is the only thing to create: no notification policy is needed, because the agent's rules name the contact point themselves, and the agent never creates or changes policies.
- When a wake-up's `truncatedAlerts` is above 0, the agent lists the firing alerts itself and matches them by the same rule, instead of missing the ones the notification left out.

## 1.4.0

- Tripwires: for a problem it has evidenced that could come back, the agent can set a managed Grafana alert rule that calls its webhook and wakes it to investigate in the moment. At most 5 tripwires per service and 10 in total, every one with an expiry, and a tripwire wakes the agent at most 3 times in 24 hours. The template now carries a **Grafana alert** webhook (created paused; a person turns it on after Grafana's contact point exists) and the agent's Grafana connection asks for approval on the three alert-rule tools; its read tools are narrower than a plain `read` level — only the query, dashboard and alert-state tools the agent needs.

## 1.3.0

- Works with The Fixer: tickets say where a change belongs and carry a verification query that can be run as written; a ticket labelled `fixer-mr` is left alone while its fix is in review; after the change is deployed, NightManager runs the verification query and reports whether it worked. Only a person adds `fixer-ready`.

## 1.2.0

- New, square avatar (256×256 PNG).

## 1.1.0

- Adds a default avatar. Agents created from the template start with it; people can change it afterwards.
