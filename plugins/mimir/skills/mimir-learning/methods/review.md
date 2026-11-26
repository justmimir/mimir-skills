# Review

The user asks for a review ("review what I studied", "run my review"), and you bring back what they studied before. Recalling something again after a gap, several times, keeps it far longer than one long session. An item they missed comes back at the next review. An item they recalled comes back only after a longer gap, and after about three good recalls it's done.

You only run when the user asks. Nothing reminds them, so at the end you tell them when a next review would help.

## Finding what to review

The history is the skill's own log bullets in Mimir, each with its date (`createdAt`):

1. Take `today` from `mimir status`.
2. Search for earlier sessions: `mimir search "Quiz on"`, `mimir search "Feynman check on"`, `mimir search "Why check on"`, `mimir search "Pretest on"` and `mimir search "Review on"`, with `--limit 50`. Keep only hits with `by: "agent"`. If the user named a page, add `--page` or keep only the bullets that link it.
3. Per page, collect the items that were missed, open, or unexplained, and the date of the last session that asked about each.
4. Choose up to five items:
   - Missed or open at the last session: due now.
   - Recalled once: due a week after that session.
   - Recalled twice: due three weeks after.
   - Recalled three times in a row: done, leave it out.
   - Nothing due: say so, and say when the next item will be.

If there's no history yet, say that a review works from earlier quizzes and checks, and offer one of those instead.

## Steps

1. For each chosen item, read the page again (`mimir read "<page>"`), since notes change. Write a fresh question about the same idea, not the wording from last time.
2. Ask one question and wait. Hint first if the user is stuck.
3. Check the answer against the notes. Say solid, partial, or missed, and always give the answer from the notes with its `ref`.

## Closing

Give the result in a few lines, and say when a next review would help: tomorrow for what was missed, a week or three for what was recalled.

Ask whether to save it to the journal. If the user says yes, write one bullet per page, so each page's history stays with it:

`mimir append "Review on [[<page>]]: recalled: <items>. Missed: <items>"`

Tell the user that `mimir revert` takes it back.
