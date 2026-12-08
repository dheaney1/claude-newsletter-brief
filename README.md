# Claude Newsletter Brief

**Turn a firehose of email newsletters into a five-minute briefing, twice a day.**

You subscribe to more newsletters than anyone could read. This project reads all of them for you, every morning and afternoon, and gives you one phone-friendly page: the handful of stories that matter to *you*, merged across sources, with everything else a tap away.

It runs entirely inside [Claude](https://claude.ai), on your own account and your own Gmail. There are no servers to host, no API keys, and nothing to install.

![The brief on a phone, shown with sample data](docs/images/screenshot.png)

*Screenshot uses sample data.*

## What you get

- **A short summary at the top**, 3 to 5 bullets, each linking to the full story.
- **Top stories ranked for you.** You describe what matters in plain English; Claude ranks every story against it. When five newsletters cover the same deal or breach, you see one story with all five sources.
- **Morning and evening editions.** Each covers exactly what arrived since the last one, so nothing repeats and nothing is missed. Monday morning picks up the weekend.
- **Go deeper on demand.** On any story, Claude rereads the original emails and writes a longer briefing, or answers your question.
- **Tune as you read.** "More like this" and "Less like this" buttons teach it your taste.
- **No partisan politics**, unless it bears on your interests.
- **Two weeks of history**, with arrows to step through past editions.
- **A shareable edition.** Send the link to colleagues; they see a cleaned copy with no email links, tracking links or personal settings.
- **New newsletters are picked up automatically.** Anything with your Gmail label is included.

## How it works

```mermaid
flowchart LR
    A[Newsletters arrive<br/>in Gmail, labeled] --> B[Scheduled task<br/>6:07 AM and 4:07 PM]
    B -->|reads via Gmail connector| A
    B -->|Haiku: extract stories<br/>Opus: rank and merge| C[(Page storage<br/>private + shared edition)]
    C --> D[The brief page<br/>bookmarked on your phone]
    D -.->|if a run is late,<br/>the page builds it| C
```

Two Claude scheduled tasks build an edition each morning and afternoon and save it into the page. Opening the page just reads the saved edition, so it loads instantly. If a scheduled run ever fails, the page builds the edition itself when you open it. More in [How it works](docs/how-it-works.md).

## Quick start (about 15 minutes)

**You need:** a paid Claude plan (Pro, Max, Team or Enterprise) with the Gmail connector added.

1. **Label your newsletters** in Gmail with a label called `Newsletters` (a filter per newsletter does this automatically).
2. **Publish the page:** in a new Claude chat, attach [`src/newsletter-brief.html`](src/newsletter-brief.html) and paste the prompt from [`prompts/publish-page.md`](prompts/publish-page.md).
3. **Open the page**, allow Gmail and Claude when asked, and write your interests in **Settings → What matters to me**. Start from one of the [example profiles](examples/profiles/).
4. **Schedule two tasks** at [claude.ai/code/routines](https://claude.ai/code/routines) using [`prompts/scheduled-task.md`](prompts/scheduled-task.md): one morning, one evening.
5. **Bookmark the page** on your phone.

Full walkthrough: [docs/setup.md](docs/setup.md).

## Documentation

| Guide | What's in it |
|---|---|
| [Setup](docs/setup.md) | Step-by-step installation and scheduling |
| [How it works](docs/how-it-works.md) | Architecture, data flow, models, what's stored where |
| [Tuning](docs/tuning.md) | Writing a good profile, fixing an unbalanced brief |
| [Privacy](docs/privacy.md) | Private vs shared edition, what is and isn't shared |
| [Newsletters](docs/newsletters.md) | Suggested newsletters by topic |
| [Troubleshooting](docs/troubleshooting.md) | Common problems and fixes |
| [Updating](docs/setup.md#updating-to-a-new-version) | Moving to a new release without losing history |

## Cost and limits

- **Usage:** each edition runs on your own Claude plan (Haiku for extraction, Opus for ranking). Two editions a day use 2 of a Pro plan's 5 daily scheduled runs.
- **Source of truth:** the brief summarizes your newsletters. Background notes come from Claude's general knowledge and are labeled as such. Check the original before acting on anything important.
- **Gmail only**, for now.

## Contributing

Bug reports and ideas are welcome: [open an issue](../../issues/new/choose). Pull requests too; see [CHANGELOG.md](CHANGELOG.md) for what's changed.

## License

[MIT](LICENSE)
