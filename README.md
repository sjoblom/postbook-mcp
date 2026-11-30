<img src="logo.png" alt="Postbook" width="96" align="right">

# Postbook

**Send articles, PDFs and AI answers to your Kindle as ebooks.**

[![Postbook MCP connector](https://glama.ai/mcp/connectors/app.postbook/postbook/badges/score.svg)](https://glama.ai/mcp/connectors/app.postbook/postbook)

Postbook is a remote MCP server. Connect it to your AI assistant once, then ask it to send an article, a post or thread, a PDF or its own answer to your Kindle. Postbook makes a proper ebook, with a cover and a contents page, and emails it to your Kindle.

```
https://postbook.app/mcp
```

Streamable HTTP, with OAuth 2.1 sign-in: you sign in to Postbook and allow the connection. New to Postbook? Setting up your Kindle is part of signing in.

This repository holds Postbook's listing files only. The server is hosted at postbook.app and isn't open source.

## Connect

| Assistant | How |
|---|---|
| **Claude** (claude.ai, desktop, phone) | Customize → Connectors → Add custom connector, and paste the address. Or use [Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Postbook&connectorUrl=https%3A%2F%2Fpostbook.app%2Fmcp). |
| **Claude Code** | `claude mcp add --transport http postbook https://postbook.app/mcp`, then `/mcp` to sign in. |
| **ChatGPT and Codex** | Customize → Plugins → Add → Add custom MCP server, and paste the address. |
| **Grok** | [grok.com/connectors](https://grok.com/connectors) → New Connector → Custom, and paste the address. |
| **Gemini CLI** | `gemini extensions install https://github.com/sjoblom/postbook-mcp` |
| **Any MCP client** | Add `https://postbook.app/mcp` as a remote (streamable HTTP) server. Postbook supports dynamic client registration and client ID metadata documents. |

Step-by-step instructions: [postbook.app/assistants](https://postbook.app/assistants).

## What you can ask

- "Send this article to my Kindle: &lt;link&gt;"
- "Send your answer to my Kindle as a book."
- "Send these three papers to my Kindle as one book."
- "Did it go?"

It sends articles and web pages; posts and threads from X, Bluesky, Mastodon and Threads; PDF links and arXiv papers; and the assistant's own answers. In ChatGPT, it also takes files you attach: PDF, EPUB, Markdown and text. It can't send videos, podcasts, music or LinkedIn posts, and some sites keep it out.

## Tools

| Tool | What it does |
|---|---|
| `send_book` | Sends one article, post, PDF, file or answer to your Kindle as a book. |
| `send_bundle` | Sends several pieces as one book, in order (`send_as_one_book` in ChatGPT). |
| `get_send_status` | Says whether a book went out. |
| `list_recent` | Lists the books you sent lately, from any app. |
| `resend_book` | Sends one of those books again. |
| `list_edition` | Shows what's in your next daily or weekly edition, if you have one. |
| `send_separately` | Takes a piece out of the edition and sends it on its own now. |
| `remove_from_edition` | Takes a piece out of the edition. |
| `send_edition_now` | Sends the edition now instead of at its usual time. |

## Cost

The same as Postbook's apps: your first 3 books are free. After that, a subscription, which you start in the Postbook app on iPhone, Mac or Android.

## Privacy

Postbook gets only what you ask your assistant to send: a link, a file or the text of an answer. It never reads your chats. What it receives is kept for 7 days to make the book, then deleted. See [postbook.app/privacy](https://postbook.app/privacy). To disconnect an assistant, go to [your account](https://postbook.app/setup).

## Support

[postbook.app/support](https://postbook.app/support)
