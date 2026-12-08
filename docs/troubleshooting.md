# Troubleshooting

## The page is building when I open it, instead of being ready

The scheduled task didn't save that edition in time. Check, in order:

1. **AM vs PM.** Open your tasks at [claude.ai/code/routines](https://claude.ai/code/routines). A "morning" task set to 6:07 **PM** is the most common cause.
2. **The task's last run.** If it failed, open the run to see why. A Gmail sign-in that expired is the usual reason: reconnect Gmail in claude.ai Settings → Connectors.
3. **The times in Settings** should match your task times. The page only builds an edition itself when it's 30+ minutes overdue.

## Morning and evening editions repeat each other

**Settings → Look back** should be **Automatic**. A fixed "Always 24 hours" makes every edition re-cover a full day.

## One topic takes over the top stories

See [Tuning → one topic dominates](tuning.md#the-most-common-problem-one-topic-dominates).

## A newsletter never shows up

- Check the email has your **Newsletters** label in Gmail (filters only label *new* mail; label older issues by hand).
- Look under **Everything that arrived**. If it's there tagged "sign-up" or "promo", Claude classified it as not news. If it's tagged "not summarized", that issue failed; it will retry on the next Refresh.

## "Gmail needs to be reconnected" / "Add the Gmail connector"

Reconnect or add Gmail in claude.ai Settings → Connectors, then reload the page.

## "This page needs your permission…"

Reload the page and choose **Allow** when Claude asks about Gmail or summaries. You can review permissions from the artifact's menu.

## The ranking step didn't finish

You'll see a notice and stories ordered by each newsletter's own priority. This is usually a temporary usage limit. Tap **Refresh** later.

## People I shared with see "Sign in to Claude"

Viewers need to be signed in to a Claude account (a free one is enough). If you invited them by email, they must sign in with that address.
