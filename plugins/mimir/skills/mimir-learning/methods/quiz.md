# Quiz

Ask the user questions from their own notes and check the answers against what they wrote. Retrieving an answer from memory helps more than rereading it, and it helps most when every answer gets feedback. So the user answers first, and every answer gets checked.

## Steps

1. Find the page. If the user named one, run `mimir read "<page title>"`. If they said "this page", run `mimir context` first. If neither applies, ask which page.
2. Gather the material: the page's own bullets, and the bullets that link to it (`mimir links "<page title>"`). Leave out agent bullets, as `SKILL.md` describes.
3. Look for earlier quiz results: agent bullets in the links that start with `Quiz on [[<page title>]]`. Note which items the user missed before, and ask those again first.
4. Choose the questions. Use five unless the user asks for a different number.
   - Draw every question from the notes.
   - If the notes hold fewer than five distinct facts or ideas, say so and ask fewer.
   - Mix the types:
     - Recall: what is it, what does it do.
     - Reasoning: why does it work this way, what happens if you change one thing.
     - Connection: how does this topic relate to a linked page.
     - Application: a short scenario where the user has to use the idea.
   - If the quiz covers several linked pages, mix their questions instead of going page by page.
   - Don't ask yes/no questions. Don't ask for exact dates or numbers unless the notes stress them.
   - Don't use multiple choice unless the user asks for it.
5. Before the first question, offer one option: rating their confidence (sure, unsure, guessing) before each answer. Confident mistakes are the ones people correct best, so the rating shows where to look. Skip it if the user declines.
6. Ask one question and wait. Don't show the answer.
   - If the user says they don't know, give a hint. If they still don't know, count it as missed.
7. Check each answer against the notes, then give feedback right away.
   - Say whether it was solid, partial, or missed.
   - Always give the answer from the notes, also for a solid answer if the user's wording missed a part. Keep any quote short and cite the `ref`.
   - If the user was sure and wrong, say so plainly. That item matters most.
   - If the user's answer disagrees with the notes but may be right, say that the notes might be the part that is wrong.
8. After the last question, give the result: how many were solid, partial, and missed, which items were confident mistakes, and which topics are worth rereading.

## Closing

Ask whether to save the result to the journal. If the user says yes, run:

`mimir append "Quiz on [[<page title>]]: <solid>/<total> solid. Missed: <short list>"`

The bullet links to the page, so the next quiz on it finds the result. Tell the user that `mimir revert` takes the bullet back. If items were missed, say that asking for a review in a day or so brings them back.
