# Tuning what you see

Everything about ranking comes from one setting: **Settings → What matters to me**. Every edition reads it, whether built by a scheduled task or by the page.

Changes apply from the next edition. Tap **Refresh** to re-rank the current one now.

## Write a profile that ranks well

Claude follows specific instructions much better than general descriptions.

| Works well | Why |
|---|---|
| **A numbered priority list** | Sets the order directly |
| **Concrete examples** ("VPNs, firewalls, identity providers") | Tells Claude what counts |
| **A "rank lower" list** | Pushes down what you're seeing too much of |
| **A target mix** ("about half business and world news") | Stops one topic taking every top slot |
| **Primary sources per topic** ("treat Risky Bulletin as primary for cyber") | Breaks ties between overlapping newsletters |

See the [example profiles](../examples/profiles/) for full versions.

## The most common problem: one topic dominates

The topic you describe in the most detail wins the most top stories. A profile that opens with a job title and spells out five security interests, then mentions "business" in passing, will fill the top stories with security news even if most of your newsletters are about business.

Fix it by giving other topics the same specificity, and by stating a mix:

> Treat the brief as a balanced executive briefing: of the top stories, aim for roughly half business, markets and world news, and no more than half cybersecurity. Merge related vulnerabilities into one story rather than giving each its own slot.

## More like this / Less like this

Under each top story (and inside each expanded topic item) are two buttons. A tap:

1. asks Claude for a general topic phrase for the story (for example "retail earnings reports", not the specific company),
2. adds it to a `More like this:` or `Less like this:` line at the end of your profile,
3. shows you what it saved, with **Undo**.

Each list keeps your 15 most recent phrases. Tapping the opposite button on a similar story moves the phrase. You can edit or delete these lines in Settings like any other text. If a saved phrase is too broad (say, "technology news"), narrow it by hand.

## Politics

Partisan politics (elections, campaigns, polls, politicians' statements and feuds) is always left out. Policy that directly affects technology, security, business or markets stays in, described neutrally. Filtered items still appear by subject line under **Everything that arrived**, marked "left out of your brief".
