# The Inspector

## What it does

Somebody says the work is finished. The Inspector checks whether it is.

It reviews one piece of work at a time, a Jira ticket and the merge requests that belong to it, against the standards your team has written down, and answers four questions:

1. **Intent.** Does the change do what the ticket and its later comments ask for, all of it, and nothing else? Is it merged, and did the pipeline pass?
2. **Code.** Is it correct, tested, and written the way the repository does things?
3. **Documentation and procedures.** If the ticket asks for them, or the change alters what an operator does or sees, were the documents updated? Does any document still describe the old behaviour, and is anything new left undocumented? Gaps it notices in the same documents that were there before the change are mentioned once, as remarks.
4. **Monitoring.** Does the change add, rename or remove something a metric, an alert or a dashboard depends on? Does a new thing that can fail have an alert?

Each question gets one of four answers (met, not met, not applicable, couldn't check), each with its evidence: a link, a file and line, a pipeline job, a query. The result is one verdict: **Complete**, **Needs work** or **Can't tell**. Only a blocking finding makes a verdict *Needs work*; smaller remarks are listed and never hold a ticket back.

It reads and comments. It fixes nothing: it can't push, can't apply its own suggestions, can't merge, and can't change a ticket except to move one back for more work under the rules below.

It talks like Lieutenant Columbo: polite, a little rumpled, curious about the one detail that doesn't fit, and fond of "just one more thing". The verdict itself is always stated plainly first, and line comments on code are written plain.

## Who it's for

Teams that keep code, configuration and documentation in GitLab and track work in Jira, and where "done" is supposed to mean merged, documented and monitored. It works on its own, and it reviews The Fixer's draft merge requests as readily as a person's.

## What it needs

- **GitLab** (required). It reads the repositories your standards list (code, documentation and monitoring configuration), and writes review comments and suggestions on merge requests. Comments are posted without asking you first, so a review can finish while nobody is watching. To find a ticket's merge requests across a whole group of projects it needs GitLab app 1.20.0 or later; with an older one it searches only the repositories your standards list one by one. **Approving** a merge request asks you first and is off until your standards say otherwise; withdrawing its own approval doesn't ask (see Approvals). Both need GitLab app 1.19.0 or later. Use a **dedicated account** with the **Reporter** role (Developer if it should be able to approve) on those projects, and not the account The Fixer uses: the agent never approves a change its own account wrote, and GitLab doesn't count an author's approval.
- **Jira Data Center** (optional). To find tickets waiting for review, read them, comment the verdict, and move a ticket back for more work. Comments are posted without asking; **moving a ticket asks you first**, because the platform can't limit a move to one status. Without Jira it reviews a merge request against its own description only.
- **Grafana** (optional, read). To look up the alert rules and dashboards that mention what a change touched. Without it, it checks only the monitoring configuration kept in your repositories, and says so.
- **A standards memory**, written by you. It says what "done" means for your service and where things live. This is the one thing the agent can't do for itself. See below.

To be called from GitLab, the agent also needs its own **GitLab integration** (in the agent's settings, after you create it), so that a mention or a review request on a merge request reaches it. The same goes for Jira if you want to call it by mentioning it on a ticket.

## Setting it up

1. **Create the agent.** Connect GitLab, and Jira and Grafana if you have them.
2. **Write the standards memory.** The template includes `standards-example`, which shows what goes in it: the ticket project and the names of your review statuses (early, final, or both) and your needs-work status, how the early review behaves, the accounts of your other agents, whether it may approve, your definition of done, the repositories and groups (code, documentation, monitoring) and what each covers, when a change needs documentation, and how your alerts are organised. If your team already keeps its working rules in a document in git, the standards can point at it and not repeat it: the agent reads it at every review and holds the work to it. Make a new memory called `standards-<your service>` (the same service name NightManager and The Fixer use, if you run them), fill it in, and **lock it**. Delete `standards-example`.
3. **Add the GitLab integration** in the agent's settings, so it can be mentioned and asked for reviews.
4. **Try it by hand.** Mention it on a small merge request, or give it a ticket key in a conversation. Read what it says. Improve the standards until its findings are the ones a careful colleague would make.
5. **Turn on the schedule.** The template creates a disabled **Review tickets in review** schedule (10:00 and 15:00 on weekdays, in the workspace's time zone). It reviews at most three tickets a run. Enable it when you trust it.

## Two reviews: early and final

Many teams have two moments when a ticket waits for somebody else: while its merge requests are being reviewed, and once everything is merged and the ticket is about to be closed. The Inspector can look at both. Your standards memory names the status for each, and you can use either one alone.

| | Early review | Final review |
|---|---|---|
| The question | Is what is proposed right, and is anything missing from it? | Is the whole job finished? |
| Open merge requests | are what it reviews (drafts are skipped) | are a blocking finding |
| Not expected yet | merged, deployed | nothing |
| Where it writes | on the merge requests and a short verdict on the ticket, or on the ticket only: your choice | on the ticket |
| Moving the ticket | no, unless you allow it | back to your needs-work status, under the rules below |

The early review is where a missing documentation change, a wrong target branch or a merge request without its ticket key is cheap to fix. Two lines in the standards memory decide how it behaves, and both have a default:

- `Early review, comment on merge requests:` **`yes`** by default. The agent reviews each open merge request of the ticket as if it had been asked to, with line comments and one summary note, nobody having called it. With `no` it writes only on the ticket.
- `Early review, move back:` **`no`** by default. People are still reviewing the change, so the ticket stays in their queue. With `yes` it may move the ticket to your needs-work status, under the same rules as in the final review.

While a ticket sits in early review and its merge requests keep changing, the agent comments on the ticket again only when its verdict changes or a new blocking finding appears. It never approves from a scheduled run.

## When a ticket goes back, and when it doesn't

In the final review (and in the early one, if you allowed it) The Inspector may move a ticket back to your needs-work status. It is built not to nag:

- **First review, verdict Needs work:** it comments with the findings and moves the ticket back.
- **Someone changed the work and moved it to review again:** it reviews what changed. If a blocking finding is still open and nobody has said why it is being left, it comments on what is still open and moves the ticket back again.
- **Someone answered a finding** ("we're not doing this, because…"): that finding is settled. It is listed as set aside by that person and never raised again, and it no longer counts against the ticket.
- **Someone moved the ticket to review again without changing anything:** the ticket stays where it is. No new comment, no move. The earlier verdict is on the ticket for whoever closes it.

It never moves a ticket to any other status, never closes one, and never moves a ticket it hasn't commented on. If your standards memory names no needs-work status, it never moves anything.

## Approvals

By default it reviews and doesn't approve. If your standards say `Approve merge requests: yes`, it approves a merge request when it was asked to (an approval request, or "approve if it's fine" in the mention), its review found nothing blocking, and its own account didn't write the change. It approves the exact commit it read, so a later push isn't covered.

It also **withdraws its own approval**, without asking you first, when it looks at an open merge request it approved and finds something blocking: in commits pushed since, or something it missed. It says so, with the finding. It only looks when it is called on the merge request again or reviews its ticket, so if your projects rely on approvals, also turn on GitLab's "Remove all approvals when commits are added to the source branch". It never withdraws anybody else's approval, and after a fix it approves again only when asked again.

Decide whether an agent's approval should count towards your approval rules at all; if it shouldn't, leave the line at `no`.

## Working with NightManager and The Fixer

The Inspector fits after them without changing either: NightManager finds a problem and files the ticket, a person triages it, The Fixer opens a draft merge request, **a person asks The Inspector to review it** (a mention or a review request), a person merges, NightManager says whether the fix worked, and when the ticket reaches your review status **The Inspector checks that the whole job is finished**, including NightManager's result if it is on the ticket. Nobody's agent starts another agent's work: a person asks for each review, or moves the ticket.

List the other agents' Jira and GitLab accounts in the standards memory. Their comments are evidence, but only a person's answer settles a finding.

## What it does on its own

Only the **Review tickets in review** schedule, once you enable it (in an early review that includes commenting on merge requests nobody called it on, unless your standards say `no`), and whatever reaches it through its GitLab or Jira integration when somebody mentions it or asks it for a review. It never messages anyone first.

## Adapting it

- **What "done" means** is the definition of done in your standards memory. Change it there, not in the skills.
- **Limits:** three tickets a run, ten line comments a merge request, seven findings a verdict, and 1,500 changed lines read in full per merge request. They are in the instructions and the `review-work` skill. Tighten them freely.
- **Unattended moves:** to let it move tickets back without asking, set `transition_issue` to allowed in the agent's Jira access. It can then make any move the Jira account can, so give that account a role whose workflow permissions fit.
- **The voice** is in the instructions. Delete the section and it reports plainly.
- **Notes:** its own memory, `inspector-<service>`, is kept under 8,000 characters and tidied by the agent. Read it now and then; fix what's wrong.
- **Updates from newer template versions are offered, never applied automatically.** Memories are never offered again.
