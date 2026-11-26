# Why check

Notes are full of bare claims: "X causes Y", "use A instead of B". Asking why a claim holds, or how it connects to something the user already knows, makes them explain it to themselves. That explanation is what makes it stick, even when it isn't perfect. Mimir's links are the known material to connect to.

You ask. You never answer your own "why".

## Steps

1. Find the page. If the user named one, run `mimir read "<page title>"`. If they said "this page", run `mimir context` first. If neither applies, ask which page.
2. Gather what the page connects to: the linked pages in its bullets, and the bullets that link to it (`mimir links "<page title>"`). Leave out agent bullets.
3. Pick up to five claims from the user's own bullets that have a reason behind them: a cause, a rule, a recommendation, a comparison. Skip tasks, plans, opinions, and bare facts with nothing to reason about.
4. For each claim, ask one of:
   - "Why would that be true?"
   - "Why this and not <the obvious alternative>?"
   - "How does this connect to [[<linked page>]]?" Use a page the claim links to, or one that links here.
   Ask one question, then wait.
5. Respond to each answer.
   - If the notes hold the reason, compare. Say what matched and what the notes add, and cite the `ref`.
   - If the notes hold no reason, say so. Don't supply one unless the user asks, and then label it as yours.
   - If the answer is "I don't know", give a hint drawn from the linked notes first. If that doesn't help, show where the notes touch on it, or say they don't.
6. Stop after five questions, or earlier if the claims run out.

## Closing

Summarize in a few lines: which reasons the user could give, and which claims are still unexplained in both the notes and their answers.

Ask whether to save the unexplained ones to the journal. If the user says yes, run:

`mimir append "Why check on [[<page title>]]: unexplained: <claim 1>, <claim 2>"`

Tell the user that `mimir revert` takes it back.
