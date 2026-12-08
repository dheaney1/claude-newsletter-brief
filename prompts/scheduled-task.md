# Scheduled-task prompt

Create **two** scheduled tasks at [claude.ai/code/routines](https://claude.ai/code/routines) with the prompt below. Replace `PAGE_LINK` with your page's link in both.

| Task | First line | Schedule | Model | Connectors |
|---|---|---|---|---|
| Newsletter brief, morning | `EDITION: am` | Daily, **6:07 AM** your time | Claude Opus | Gmail only |
| Newsletter brief, evening | `EDITION: pm` | Daily, **4:07 PM** your time | Claude Opus | Gmail only |

> **Check AM vs PM.** A morning task accidentally set to 6:07 **PM** is the most common setup mistake. The page will still build the morning edition when you open it, but you'll wait for it.

Running a few minutes past the hour starts more reliably than exactly on the hour and leaves time to finish before 6:30 and 4:30. If you pick different times, enter them in the page's **Settings → Morning and evening edition times**.

After creating each task, click **Run now** once to test it, then open the page to confirm the edition appeared.

## The prompt

```text
EDITION: am
(For the evening task, change the line above to EDITION: pm. Everything else stays the same.)

Build one edition of my newsletter brief and save it into my page at PAGE_LINK. Work without asking me questions; nobody is watching this run.

1. Settings and window. Using your artifact tools, read the page's database at that link (db_get or read_db, whichever you have): collection "data/users/me", doc "settings". Use its label (default "Newsletters"), hours and profile (what I care about; lines in it starting "More like this:" or "Less like this:" are my feedback, so rate and rank stories of those kinds higher or lower). This run's slot is today's date in my time zone plus the edition, for example 2026-11-20-am. List collection "data/users/me". Brief docs are named brief-YYYY-MM-DD-am or brief-YYYY-MM-DD-pm; an older name without -am or -pm counts as am. The window ends now. If hours is "auto", the window starts at the windowEnd of the newest brief whose slot is earlier than this run's slot, but never more than 7 days back; if there is none, it starts 72 hours ago for a Monday morning edition and 24 hours ago otherwise. If hours is a number, start that many hours ago, or earlier if the previous brief's windowEnd is earlier.

2. Gather. With the Gmail connector, call search_threads with query "label:<label> newer_than:<N>d" (N = the window length in days, rounded up), pageSize 50, following nextPageToken. Open each thread with get_thread, messageFormat PLAIN_TEXT. Keep each message whose internalDate falls inside the window. Handle one email at a time and append its notes to a scratch file, so you never hold every email at once.

3. Notes per email (an "issue"): key ("m" + message id), msgId, threadId, sender, displayName (from addressDisplayNames), subject, date (internalDate, ms), gmailUrl (the message's viewUrl), webUrl (the issue's "view in browser" or "read online" link, or ""), site (the publication's homepage, such as "https://www.axios.com/", or ""), newsletter (the name a reader would recognise), kind ("content", "onboarding", "promo" or "admin"), category, action (what the email asks me to do, under 12 words, or ""), and items. Items: up to 8 news items, most important first, skipping ads, sponsor sections and housekeeping. Each item: headline (12 words or fewer, your own words), summary (1 to 2 factual sentences from the email only), importance (1 to 5; 5 = I'd be caught out not knowing it today), relevance (under 20 words on why I'd care, or ""), category, political (true for elections, campaigns, polls, partisan conflict or politicians' statements that don't directly affect security, technology or AI, business, markets or the economy; otherwise false), links (up to 3 URLs from the email that point to the underlying stories; never unsubscribe, sponsor or social links). Categories: cyber, ai_tech, business, policy_world, local, science_health, lifestyle, other. Number all items across all issues i1, i2, i3 and so on, newest issue first.

4. The brief. Using only non-political items from content issues, write synth = {lede, top, sections, themes}.
- top: 5 to 8 stories (fewer if little arrived), ranked for my profile, then by how many newsletters covered them. Merge the same development across newsletters and list every item id. Each: title, summary (2 to 3 sentences with concrete facts), why (one sentence; no personal details such as where I live or work), importance (1 to 5), items (ids), background (1 to 2 sentences of general context, or ""), disagreement (where sources differ or a claim is unconfirmed, or "").
- lede: 3 to 5 short bullets of equal weight, each {text, story (0-based index into top, or -1), item (the best item id when story is -1, else "")}.
- sections: in the order cyber, ai_tech, business, policy_world, local, science_health, lifestyle, other; each {category, takeaway (one sentence), items (the remaining ids, most important first; no top-story items, no importance-1 items, one per near-duplicate)}.
- themes: 0 to 3 sentences on patterns across newsletters.
Leave partisan politics out everywhere. Keep policy that directly affects security, technology or AI, business or markets, described neutrally.

5. Save my edition. Write this JSON to a file: {"v": 3, "key": the date as YYYY-MM-DD, "run": the edition ("am" or "pm"), "slot": "<key>-<run>", "builtAt": now in ms, "builtBy": "scheduled", "windowStart", "windowEnd" (ms), "hours" (window length, rounded), "label", "openFails" (threads you couldn't open), "issues", "synth", "synthError": ""}. Keep it under 240 KB; if needed, first drop relevance and links from items with importance 2 or less. Write it to the page's database with your artifact tools (db_write or write_db, a full "set"): collection "data/users/me", doc "brief-<slot>". If an older-style doc for the same slot exists (brief-YYYY-MM-DD for a morning slot), delete it from "data/users/me" and "shared".

6. Save the shared edition. Make a copy that keeps only content issues, each reduced to {key, newsletter, date, category, site, webUrl, items}. Drop political items, and reduce each item to {id, headline, summary, importance, category, links}. Remove every link that could identify me. Keep a link only if all of these hold: it is https; no query string is left after removing utm_* parameters; its host does not start with click., links., email., t., trk., track., go., r., nl., mail. or similar; it is not on an email-service domain (list-manage, sendgrid, mailgun, hubspotlinks, beehiiv, convertkit, cmail, createsend, exct.net, sailthru, mandrillapp); and its path has no /redirect/, /r/, /track or /click segment and no segment of 32 or more random characters. Apply the same test to webUrl and use "" if it fails. Keep synth unchanged. Add "edition": "shared" plus the same v, key, run, slot, builtAt, builtBy, windowStart, windowEnd and hours. Write it the same way: collection "shared", doc "brief-<slot>".

7. Tidy. Delete brief docs dated more than 14 days ago from both "data/users/me" and "shared".

8. Finish with two lines: how many issues you summarized, and anything that failed.
```
