---
name: inspector-memory
use-it-when: "Use before reading or writing any memory: the split between the standards memory people keep and your own notes, what is worth recording after a review, the layout, and how to keep your memory small."
---
Two memories per service. One is the measure, and it isn't yours. One is your notebook, and it is.

## The measure: `standards-<service>`

Written and kept by the people who run the service, and **locked**: the platform refuses any change or deletion by you. It holds the ticket project and the names of the review and needs-work statuses, the other agents' accounts, whether you may approve, the definition of done, the repositories and what each covers, and how documentation and monitoring are organised.

Read it before every review. Never try to save to it, even to fix a typo. If something in it looks wrong or missing (a documentation path that doesn't exist, a status with a different name), write one line about the difference in your own memory, and mention it in your answer so a person can correct it.

The service name after `standards-` is the same one NightManager's `service-<service>` and The Fixer's `repos-<service>` use, where a team runs them. A `standards-` memory that begins with `EXAMPLE` only shows the format: ignore it.

## The notebook: `inspector-<service>`

Create it the first time you review something for a service. Tools: `memory_list`, `memory_get`, `memory_search`, `memory_save` (`key`, `title`, `description`, `content`), `memory_delete`; from the shell, `aurora-agent call aurora memory_get key=…`. A save **replaces the whole text**: read first, change, save the complete result.

Keep it in this order:

```
# The Inspector notes: <service>
Supplements `standards-<service>`. Last tidied: <date>.

## Reviews in hand            (ticket key or merge request, the stage for a ticket (early or final), verdict, date,
                               the commits you read, also when you looked again and wrote nothing; anything
                               requested and still pending: `verdict requested`, `move requested`, `approval requested`;
                               for a merge request you approved: `approved at <sha>`, later `approval withdrawn <date>`)
## Left alone                 (ticket key, date, why: put back into review unchanged, or a move that was refused)
## Set aside by people        (ticket or merge request, the finding in a few words, who, their reason)
## Where things really are    (per repository: where the documents and alert rules for it turned out to be,
                               search terms that work, a pipeline job that is always red)
## Documentation gaps mentioned   (file and line, the gap in a few words, where you mentioned it, date)
## Differences from the standards memory   (one line each, until a person has fixed it)
```

Write down only what a later run would do better for knowing. The verdict itself is on the ticket or the merge request: don't copy findings here, only that you reviewed, at which commits, and what is pending. Never write secrets.

The line for a merge request holds the head commit you read. When you are called on it again, that is where the second review starts.

## Keeping it small

A memory that only grows costs money and attention in every later run. The budgets are hard:

- **At most 8,000 characters** (about 100 lines). One save is limited to 12,000.
- **Reviews in hand:** one line each. A ticket leaves the section when it is closed or has been out of both review statuses for 30 days with nothing pending; a merge request when it is merged or closed. Then it is deleted, not moved.
- **Left alone:** at most 20, none older than 60 days. It is what stops you mentioning the same ticket in every report.
- **Set aside by people:** kept as long as the ticket or merge request is open, at most 20. These are promises not to raise something again.
- **Documentation gaps mentioned:** at most 20, none older than 90 days. Delete a line when you see the document fixed. It is what stops you raising the same old gap in every review (`docs-check`, "Gaps that were there before").
- **Where things really are:** merge repeats into one line with its last-confirmed date; delete what the standards memory now says; delete what hasn't mattered for 90 days.

### On every save

1. `memory_get` the current text.
2. Update an existing line before adding one.
3. Apply the budgets to the **whole** text, not just your new lines.
4. Build the final text in a file under `/tmp/aurora-agent/`, check its length with `wc -c`, tidy further if it's over. Never trim by cutting off the end.
5. Save, then `memory_get` again and check it's complete and your change is in it. Report an update as done only after that.

Never drop in a tidy-up: a request that is still pending approval; an `approved at` note on a merge request that is still open; a finding somebody set aside on work that is still open; a difference from the standards memory that isn't fixed yet.

### Scheduled tidy-up

If the `Last tidied` date is more than 30 days old, or missing, tidy the notebook at the start of the run before doing anything else, and update the date. If a person asks you to clean up, do the same and tell them what went.
