# Privacy

## Where your data goes

- **Your email is read through your own Gmail connector**, by your own Claude account. Nothing is sent to any server run by this project, because there isn't one.
- **The page only reads.** It searches your Newsletters label and opens those threads. It never sends, labels, deletes or replies to email.
- **Summaries are stored in the page's storage** in your Claude account, and deleted after 14 days.

## Your edition vs the shared edition

The page knows whether the viewer is its owner. Claude answers that from the signed-in account, so it can't be faked by editing the link.

| | You (owner) | Anyone you share with |
|---|---|---|
| Summary, top stories, topics | ✓ | ✓ |
| Links to the original articles | ✓ | Only links that pass the scrubbing below |
| Links to your Gmail | ✓ | ✗ |
| "Needs you" (verify, renew…) | ✓ | ✗ |
| "Everything that arrived" (subject lines) | ✓ | ✗ |
| "For you" relevance notes | ✓ | ✗ |
| Your settings and profile | ✓ | ✗ |
| Political items | Subject line only | ✗ |
| Go deeper / Ask | ✓ | ✗ |

The separation is enforced by storage permissions, not just by the page's code: your private edition sits where Claude's servers refuse to return it to any other account.

## Link scrubbing

Newsletters often route links through redirects that carry your subscriber ID. Sharing those would let others act as you (for example on unsubscribe or preference pages). Before a link goes into the shared edition, it must:

- be `https`,
- have no query string left after removing `utm_*` and similar tracking parameters,
- not be on a click-tracking host (`click.`, `links.`, `email.`, `t.`, `trk.` …) or an email-service domain (Mailchimp, SendGrid, HubSpot, beehiiv, ConvertKit and others),
- not contain a redirect path (`/r/`, `/redirect/`, `/click`, `/track`) or a long random-looking token.

Links that fail are dropped; the story then links to the publication's homepage instead.

## Sharing

Use the page's **Share** button in claude.ai. Inviting people by email is safer than "anyone with the link". Use **Preview the shared edition** in Settings to see exactly what they'll see.

## Paywalled sources

The shared edition carries short summaries, not article text, and links to the publication. If you share widely, consider whether that's appropriate for the paid newsletters you subscribe to.
