# How it works

The brief is a single HTML page published as a Claude artifact. It uses four capabilities Claude gives artifacts: reading your Gmail through your connector, asking Claude to summarize, storing data, and knowing who's viewing.

## Data flow

```mermaid
flowchart TB
    subgraph Gmail
        N[Newsletters<br/>with your label]
    end
    subgraph Build["Build an edition (scheduled task, or the page as fallback)"]
        S1[1. Find labeled email<br/>since the last edition] --> S2[2. Extract stories per issue<br/>Claude Haiku]
        S2 --> S3[3. Rank, merge, summarize<br/>Claude Opus]
    end
    subgraph Store["Page storage"]
        P[(Private edition<br/>only you can read)]
        SH[(Shared edition<br/>scrubbed copy)]
    end
    N --> S1
    S3 --> P
    P -->|remove email links,<br/>tracking links, settings| SH
    P --> You[You: full brief,<br/>settings, Go deeper]
    SH --> Viewers[People you share with:<br/>read-only brief]
```

## The two steps

| Step | Model | What it does |
|---|---|---|
| Extract | Claude Haiku | Reads each newsletter and pulls out up to 8 news items, each with a headline, a factual summary, a 1–5 importance score, a topic, links to the underlying stories, and a flag for partisan politics. Welcome, promo and admin emails are recognized and kept out of the news. |
| Rank | Claude Opus | Takes every item from every newsletter, merges duplicates across sources, and writes the summary bullets, 5–8 top stories (with "why it matters", background and disagreements), topic sections and cross-newsletter themes. |

"Go deeper" and "Ask" on a story also use Opus, rereading the original emails.

## Editions and the time window

There are two editions a day, morning and evening. Each covers everything that arrived since the previous edition ended, so:

- nothing appears twice,
- Monday morning covers the weekend,
- if a run is missed, the next one covers the gap (up to 7 days).

The first edition ever covers the last 24 hours (72 on a Monday morning).

## Who builds an edition

Normally a **scheduled task** builds it a few minutes before your edition time, so the page is ready when you open it.

As a fallback, the **page builds it itself** when you open it and that edition is more than 30 minutes overdue. You'll see a progress bar for 1 to 3 minutes. You can also tap **Refresh** to rebuild the current edition, for example after changing your profile.

## What's stored

| Where | What | Who can read it |
|---|---|---|
| Your private area | Settings and each edition (all items, email links, "why it matters to you" notes) | Only you |
| Shared area | A scrubbed copy of each edition | Anyone you share the page with |

Editions older than 14 days are deleted automatically. See [Privacy](privacy.md) for exactly what the shared copy removes.
