# Publish the page

Start a **new chat** at [claude.ai](https://claude.ai), attach [`src/newsletter-brief.html`](../src/newsletter-brief.html), and send the prompt below.

Before you start, make sure the **Gmail connector** is added (claude.ai → Settings → Connectors → Gmail).

```text
Publish the attached newsletter-brief.html as a new artifact titled "Morning newsletter brief" without changing the file.

Declare these runtime capabilities:
- db with rules [{"path": "", "read": "view", "write": "owner"}]
- user
- sample
- mcp with server "Gmail" and tools search_threads and get_thread

Before publishing, run one Gmail search_threads for "label:Newsletters newer_than:1d" and open one of the threads with get_thread, so you have seen the response shape.

When it's published, give me the page's link.
```

**Keep the link Claude gives you.** You'll paste it into the scheduled-task prompt next.

If your Gmail label isn't called `Newsletters`, change it in the prompt above and later in the page's Settings.
