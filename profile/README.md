<p align="center">
  <a href="https://pasterlink.com">
    <img src="assets/pasterlink-logo.svg" width="104" height="104" alt="PasterLink logo">
  </a>
</p>

<h1 align="center">PasterLink</h1>

<p align="center">
  <strong>Paste and share text, code and links instantly.</strong><br>
  No account required to create a paste.
</p>

<p align="center">
  <a href="https://pasterlink.com">Website</a> ·
  <a href="https://pasterlink.com/features">Features</a> ·
  <a href="https://pasterlink.com/docs/api">API docs</a> ·
  <a href="https://pasterlink.com/telegram-paste-tool">Telegram bot</a> ·
  <a href="https://pasterlink.com/blog">Blog</a> ·
  <a href="https://pasterlink.com/support">Support</a>
</p>

---

## About PasterLink

[PasterLink](https://pasterlink.com) is a paste platform for sharing text, code and links with a single URL.

- **Paste without signing up.** Create and share a paste in seconds as a guest.
- **Accounts** add editing, public profiles and followers.
- **Password-protected pastes** for content you only want some people to read.
- **Creator Mode** adds paste analytics, updated every few minutes, and access to the REST API.
- **Telegram bot.** [@PasterLinkBot](https://t.me/PasterLinkBot) creates pastes from Telegram (the earlier [@PasterLink_bot](https://t.me/PasterLink_bot) still works), as a guest or connected to a Creator account. Creators can also run their own bot with the open-source [pasterlink-telegram-bot](https://github.com/PasterLink/pasterlink-telegram-bot).

## For developers

The PasterLink REST API lets Creator Mode accounts create, list, update and delete pastes, and read analytics, earnings and profile data.

```bash
curl -X POST https://pasterlink.com/api/v1/pastes \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"title": "Hello", "body": "Hello from the PasterLink API"}'
```

| | |
|---|---|
| **Base URL** | `https://pasterlink.com/api/v1` |
| **Authentication** | Bearer API key, created in the dashboard under *API keys* (Creator Mode) |
| **Rate limit** | 60 requests per minute per API key; `429` responses include `Retry-After` |
| **Safe retries** | Send an `Idempotency-Key` header when creating pastes |
| **Reference** | [pasterlink.com/docs/api](https://pasterlink.com/docs/api) |

Working in Python? `pip install pasterlink` gets the [official Python client](https://pypi.org/project/pasterlink/) ([source](https://github.com/PasterLink/pasterlink-python)). It wraps the API and adds a `pasterlink` command-line tool, including bulk uploads from a TXT or CSV file. The standalone [bulk uploader script](https://pasterlink.com/docsapi/pasterlink-bulk-uploader.zip) is still available.

## Open source

PasterLink's official open-source tools, SDKs and examples:

| Repository | What it is |
|---|---|
| [**pasterlink-api**](https://github.com/PasterLink/pasterlink-api) | OpenAPI 3.1 specification, Postman collection, cURL / Python / JavaScript examples and the bulk uploader for the REST API |
| [**pasterlink-python**](https://github.com/PasterLink/pasterlink-python) | Official Python client and `pasterlink` command-line tool: typed API client, safe retries and bulk uploads. On PyPI as [`pasterlink`](https://pypi.org/project/pasterlink/) |
| [**pasterlink-telegram-bot**](https://github.com/PasterLink/pasterlink-telegram-bot) | Self-hostable Telegram bot for managing your pastes with a Creator API key: create, list, edit and delete from your own bot, with encrypted key storage. Runs with Docker or Python. Separate from the official [@PasterLink_bot](https://t.me/PasterLink_bot) |

More repositories are listed here as they are released.

## Security

Please do not report security vulnerabilities in public issues. Contact us privately through [pasterlink.com/support](https://pasterlink.com/support).

---

<p align="center">
  <sub>The PasterLink name and logo are PasterLink brand assets and are not covered by the open-source licenses of the repositories in this organization.</sub>
</p>
