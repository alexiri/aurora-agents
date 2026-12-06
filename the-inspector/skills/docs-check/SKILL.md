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

## 2. What do the documents say now?

Find every place that describes the thing that changed. Take the names from the diff, old and new (the setting's key, the command, the job name, the path, the old value), and search the documentation paths the standards name. Clone the documentation repository read-only and search it:

```sh
git grep -n -i -e '<old name>' -e '<new name>' -- <documentation path>
```

Search the changed repository's own `README.md` and `docs/` too. Read what you find at the **default branch as it is now**, not at the time of the merge request.

## 3. Was it updated?

Look for the documentation change in three places:

1. **The same merge request**: files under a documentation path in its diff.
2. **Another merge request of the same ticket**, in the documentation repository (the `review-work` skill, "Find the work", finds them by the ticket key).
3. **The default branch**: a commit to the document after the work started, when the document now describes the new behaviour (`list_commits` with `path=<file>` and `since=<date the ticket's work began>`).

Then decide:

- **Met**: every place found in step 2 now describes the service as the change leaves it, and whatever the ticket or the standards asked for exists. Name the file and the commit or merge request.
- **Not met**: a document still describes the old behaviour, quotes the old value or name, or a required document doesn't exist. This is blocking. Name the file and line that is now wrong and quote the stale words, and name the line of the change that made it wrong.
- **Not met, but in hand**: the documentation change exists in a merge request that is still open. On a ticket in the final review, that is blocking (the work isn't in). In an early review it is met: the change is proposed, which is all that is due. On a code merge request you were called on, it is a remark: say which merge request has to land with it.
- **Couldn't check**: the standards name no documentation location, the repository isn't readable with your account, or the search terms are too general to tell. Say which, and what would let you check.

A document that mentions the new name but explains it wrongly is not met. Read the paragraph, not just the search result.

## 4. What you don't do

- You don't write the documentation, and you don't make a suggestion in a repository you weren't called on. You can say, in a sentence, what the missing paragraph has to cover.
- You don't ask for documentation the standards don't require just because it would be nice. That is a remark at most.
- You don't judge style, spelling or layout of documents unless the standards do.

## Saying it

In your answer or the verdict, this is the place for the voice's one line, after the code is dealt with: "Oh, just one more thing. `docs/operations/restart.md` still says to restart `mirror-sync`, and this change renames it." Then the plain finding: the file and line, the stale words, what the change did, and what would close it.
