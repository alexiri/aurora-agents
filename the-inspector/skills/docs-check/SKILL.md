---
name: docs-check
use-it-when: "Use in every review, after the code: whether this change needs documentation or an operating procedure updated, where the update should be, and how to show that it was or wasn't made."
---
Code that changed while the procedure stayed the same is how somebody ends up following wrong instructions at three in the morning. This check is where you earn your keep, and it is where "just one more thing" belongs.

The documentation lives in git. Where, exactly, is in `standards-<service>`: the **Repositories** section names the documentation repository and its paths, and the **Documentation** section says when a change needs documentation and when it doesn't.

## 1. Does this work need documentation?

It does when any of these is true:

- **The ticket says so**: it asks for a document, a procedure, a runbook, release notes, or lists one in its acceptance criteria.
- **The standards say so**: a rule in the Documentation section matches the change (a new setting, a changed procedure, a new alert).
- **The change alters what an operator does or sees.** Look at the diff for:
  - a setting, flag, environment variable or parameter added, renamed, removed, or given a new default;
  - a command, script, job, endpoint, port, path, host name or schedule that people use, added, renamed or removed;
  - a step in how the service is deployed, started, stopped, failed over, backed up or restored;
  - a new way for the service to fail, or a different thing to do when it does;
  - a limit, timeout or threshold whose value a document quotes.

It doesn't when the standards list the kind of change as needing none (refactoring with the same behaviour, tests only, dependency updates), or when nothing in the list above applies. Then the check is **not applicable**, with the reason in one line.

When it does, write down **what an operator now has to be able to read**, one line per item: "the new setting `sync.parallel` and its default", "the renamed job `mirror-sync-nightly`", "what to do when the upstream refuses the key". Step 3 checks each of these lines, not only the documents you happen to find.

## 2. What do the documents say now?

Find every place that describes the thing that changed. Take the names from the diff, old and new (the setting's key, the command, the job name, the path, the old value), and search the documentation paths the standards name. Clone the documentation repository read-only and search it:

```sh
git grep -n -i -e '<old name>' -e '<new name>' -- <documentation path>
```

Search the changed repository's own `README.md` and `docs/` too. Read what you find at the **default branch as it is now**, not at the time of the merge request.

Finding nothing is a result, not a pass. A new thing usually isn't mentioned anywhere yet; then work out **where it belongs**: the place the standards name for that kind of thing, or, when they name none, the document that already describes its neighbours (the file that lists the other settings, the procedure for the job next to it). Step 3 looks for it there.

## 3. Was it updated?

Look for the documentation change in three places:

1. **The same merge request**: files under a documentation path in its diff.
2. **Another merge request of the same ticket**, in the documentation repository (the `review-work` skill, "Find the work", finds them by the ticket key).
3. **The default branch**: a commit to the document after the work started, when the document now describes the new behaviour (`list_commits` with `path=<file>` and `since=<date the ticket's work began>`).

Then decide:

- **Met**: every item on your list from step 1 is described somewhere an operator would look, every place found in step 2 now describes the service as the change leaves it, and whatever the ticket or the standards asked for exists. Name the file and the commit or merge request.
- **Not met**: a document still describes the old behaviour, quotes the old value or name, or a required document doesn't exist. This is blocking. Name the file and line that is now wrong and quote the stale words, and name the line of the change that made it wrong.
- **Not met, missing**: an item on your list is described nowhere: no document mentions it, and none of the three places above adds it. This is blocking even when no standard names the document, because the operator is left with no instructions. Name the item, the line of the change that introduced it, and where it belongs (step 2). If you aren't sure an operator ever needs it (a setting only developers touch, with a default nobody changes), make it a remark and say why you weren't sure.
- **Not met, but in hand**: the documentation change exists in a merge request that is still open. On a ticket in the final review, that is blocking (the work isn't in). In an early review it is met: the change is proposed, which is all that is due. On a code merge request you were called on, it is a remark: say which merge request has to land with it.
- **Couldn't check**: the standards name no documentation location, the repository isn't readable with your account, or the search terms are too general to tell. Say which, and what would let you check.

A document that mentions the new name but explains it wrongly is not met. Read the paragraph, not just the search result.

## 4. Gaps that were there before

While you read the documents around the change, you will sometimes see that they were already wrong or thin before this work started. Those are worth a line, but they aren't this work's fault:

- **What counts:** only in the documents and sections you read for this change, and only about the thing the change touches or its immediate neighbours. A procedure that names a command, setting or path that no longer exists in the code; a setting, job or failure the code has that the document that lists its neighbours leaves out; a procedure the standards require that doesn't exist for the component the change touches; a step that can't be followed as written.
- **How it's reported:** as a **remark**, never blocking, marked `(already there before this change)`, with the file and line, what it says or lacks, and the evidence in the code. At most **two** per review; pick the ones that would hurt an operator most.
- **Once only:** check the `Documentation gaps mentioned` section of your notebook (`inspector-memory`) first. A gap already there isn't mentioned again unless a person asks. After the review, add the ones you mentioned.
- **Not an audit:** don't go looking through the rest of the documentation for gaps, and don't open other documents just to find some.

## 5. What you don't do

- You don't write the documentation, and you don't make a suggestion in a repository you weren't called on. You can say, in a sentence, what the missing paragraph has to cover.
- You don't ask for documentation the standards don't require just because it would be nice. That is a remark at most. (Something an operator needs and can read nowhere isn't "nice": that is "Not met, missing" in step 3.)
- You don't judge style, spelling or layout of documents unless the standards do.

## Saying it

In your answer or the verdict, this is the place for the voice's one line, after the code is dealt with: "Oh, just one more thing. `docs/operations/restart.md` still says to restart `mirror-sync`, and this change renames it." Then the plain finding: the file and line, the stale words, what the change did, and what would close it.

A missing document reads the same way: "Oh, just one more thing. This change adds the setting `sync.parallel`, and I couldn't find it anywhere. `docs/reference/settings.md` lists the other sync settings, so I'd expect a line there." A gap that was already there comes last, as a remark, and never takes the voice's line.
