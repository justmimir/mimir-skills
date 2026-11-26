# Pretest

Questions before reading. The user tries to answer questions about material they saved but haven't read yet, mostly getting them wrong, and then reads it. A failed attempt makes the answer stick better when they meet it. It helps for the parts that were asked about, not the rest of the material.

This only fits material the user didn't write: excerpts, quotes, and pasted text saved to read later. Pretesting someone on their own writing makes no sense.

## Steps

1. The user names the page. Mimir doesn't track what the user has read, so you can't pick one. Run `mimir read "<page title>"`.
2. Check that the page holds the text. A bare link only gives you its title (`embed.title`). Don't fetch the linked article unless the user says you may, and say that you did.
3. Tell the user in one sentence what's coming: a few questions before reading, and getting them wrong is expected and part of how it works.
4. Choose three to five questions about the main ideas of the material. Ask about what matters, since only the questions asked get the benefit. Don't show the material.
5. Ask one question and wait. Don't give hints and don't correct the answer. Note it and go on.
6. After the last question, tell the user to read the page now, and to come back when done.
7. When the user comes back, go through each question: their answer before reading, and the answer from the material, with the `ref`. Ask whether they want to try any again in their own words.

## Closing

Ask whether to save the result to the journal. If the user says yes, run:

`mimir append "Pretest on [[<page title>]]: <n> questions before reading. Still unclear: <short list>"`

The bullet links the page, so a later quiz on it finds the result. Tell the user that `mimir revert` takes it back.
