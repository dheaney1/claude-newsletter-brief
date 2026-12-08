# Setup

About 15 minutes, start to finish.

## Before you start

- **A paid Claude plan** (Pro, Max, Team or Enterprise). Scheduled tasks need one. Pro allows 5 scheduled runs a day; this uses 2.
- **Gmail connected to Claude:** claude.ai → Settings → Connectors → Gmail.
- **The page file:** [`src/newsletter-brief.html`](../src/newsletter-brief.html) from this repo (or the latest [release](../../../releases)).

## 1. Label your newsletters in Gmail

Create a label called `Newsletters`. For each newsletter, open one issue and choose **⋮ → Filter messages like these → Create filter → Apply the label: Newsletters**.

Every newsletter you add later only needs the same filter. The brief picks it up automatically.

## 2. Publish your page

Start a new chat at claude.ai, attach `newsletter-brief.html`, and send the prompt in [`prompts/publish-page.md`](../prompts/publish-page.md). Claude publishes the page and gives you its link. Keep the link.

## 3. Open the page and allow access

The first time, approve the Gmail and Claude prompts. The page builds the current edition on the spot, which takes 1 to 3 minutes.

## 4. Tell it what matters to you

Open **Settings** at the bottom of the page and rewrite **What matters to me**: your role, the topics you most want ranked highly, and anything you never want to see. Save.

Start from an [example profile](../examples/profiles/) and see [Tuning](tuning.md) for what works.

## 5. Schedule both editions

Go to [claude.ai/code/routines](https://claude.ai/code/routines) and create two tasks using [`prompts/scheduled-task.md`](../prompts/scheduled-task.md), with `PAGE_LINK` replaced by your page's link:

| Task | First line of prompt | Schedule |
|---|---|---|
| Newsletter brief, morning | `EDITION: am` | Daily, 6:07 **AM** |
| Newsletter brief, evening | `EDITION: pm` | Daily, 4:07 **PM** |

For both: choose **Claude Opus**, keep only **Gmail** under Connectors, click **Create**, then **Run now** once to test.

## 6. Match the times in Settings

If you scheduled different times, enter them in **Settings → Morning and evening edition times**. When an edition is more than 30 minutes late, the page builds it itself the next time you open it.

## 7. Bookmark the page

On your phone, bookmark the page (or add it to your home screen). A fresh edition is ready each morning and afternoon.

---

## Updating to a new version

Your settings and past editions live in the page's storage, not in the HTML, so updating keeps them.

1. Download `newsletter-brief.html` from the latest [release](../../../releases).
2. In a Claude chat, attach it and say: *"Republish my page at PAGE_LINK with this file, keeping its capabilities and data."*
3. Check the release notes in [CHANGELOG.md](../CHANGELOG.md) in case the scheduled-task prompt changed too.
