# Mailbox.org MCP Server

An MCP server that connects Claude to your mailbox.org email (IMAP/SMTP), calendar (CalDAV) and Sieve mail filters.

It runs in two modes:

- **stdio** (default): launched locally by Claude Desktop or Claude Code. Your credentials stay on your machine.
- **http**: a Streamable HTTP server you host yourself, usable from Claude Code, claude.ai and mobile. See [Hosted Mode](#hosted-mode).

## Quick Start

Requires Node.js 20+, [bun](https://bun.sh), and a mailbox.org [app password](https://support.mailbox.org/en/help/app-passwords).

```bash
git clone https://github.com/soenkenils/mailbox-mcp-server.git
cd mailbox-mcp-server
bun install
bun run build
```

Add it to Claude Desktop's `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "mailbox-mcp-server": {
      "command": "node",
      "args": ["/path/to/mailbox-mcp-server/dist/main.js"],
      "env": {
        "MAILBOX_EMAIL": "your-email@mailbox.org",
        "MAILBOX_PASSWORD": "your-app-password"
      }
    }
  }
}
```

The server reads environment variables only and never loads `.env` itself. Bun loads `.env` automatically; with plain node use `node --env-file=.env dist/main.js`. See `.env.example` for every option.

## Tools

| Area | Tools |
| --- | --- |
| Email (read) | `search_emails`, `get_email`, `get_email_thread`, `get_folders` |
| Email (write) | `send_email`, `create_draft`, `move_email`, `mark_email`, `delete_email`, `create_directory` |
| Calendar | `get_calendar_events`, `search_calendar`, `get_free_busy`, `create_calendar_event`, `update_calendar_event`, `delete_calendar_event` |
| Sieve filters | `list_sieve_scripts`, `get_sieve_script`, `create_sieve_filter`, `delete_sieve_script`, `activate_sieve_script`, `check_sieve_script`, `get_sieve_capabilities` |

Each tool documents its arguments in its input schema. A few things worth knowing:

- **Safety hints.** Every tool carries MCP annotations (`readOnlyHint`, `destructiveHint`, …) so the client can ask before risky actions. Undeclared arguments are dropped.
- **Mail is untrusted.** Message bodies in tool results are fenced with a random marker so a message cannot pose as instructions.
- **Search syntax.** `search_emails` supports `from:`, `to:`, `OR` and quoted phrases, plus date and flag filters.
- **No surprise invitations.** Calendar writes never make mailbox.org email attendees unless you pass `sendInvitations: true` (or `notifyParticipants: true` on delete). Updates use ETags, so concurrent edits fail instead of being overwritten. Recurring events are edited as a whole series only.
- **Sending attachments** is not supported.

Also included: the prompts `draft_reply` and `summarize_thread`, and the resource `mailbox://folders`.

## Configuration

Only `MAILBOX_EMAIL` and `MAILBOX_PASSWORD` are required. Everything is validated at startup.

| Variable | Default | Notes |
| --- | --- | --- |
| `MAILBOX_IMAP_HOST` / `_PORT` / `_SECURE` | `imap.mailbox.org` / `993` / `true` | |
| `MAILBOX_SMTP_HOST` / `_PORT` / `_SECURE` | `smtp.mailbox.org` / `465` / `true` | Use `false` with port 587 (STARTTLS). TLS is always required |
| `MAILBOX_CALDAV_URL` | `https://dav.mailbox.org/` | |
| `MAILBOX_CALENDARS` | all | Comma-separated calendars to allow; exact display name, URL or last URL segment. The first is the default for new events |
| `MAILBOX_SIEVE_HOST` / `_PORT` / `_SECURE` | `imap.mailbox.org` / `4190` / `false` | `false` = mandatory STARTTLS |
| `CACHE_EMAIL_SEARCH_TTL`, `CACHE_EMAIL_MESSAGE_TTL`, `CACHE_EMAIL_THREAD_TTL`, `CACHE_CALENDAR_EVENTS_TTL`, `CACHE_CALENDAR_FREEBUSY_TTL` | 5–15 min | Cache lifetimes in ms |
| `CACHE_MAX_SIZE` / `CACHE_CLEANUP_INTERVAL` | `1000` / `300000` | |
| `POOL_MIN_CONNECTIONS` | `1` (stdio), `0` (http) | IMAP connections kept open while idle |
| `POOL_MAX_CONNECTIONS` | `3` | mailbox.org limits concurrent IMAP connections; stay at 2–3 |
| `POOL_TIMEOUT_MS` / `POOL_IDLE_TIMEOUT_MS` / `POOL_HEALTH_CHECK_MS` | `15000` / `30000` / `6000` | |
| `MCP_TRANSPORT` | `stdio` | `stdio` or `http` |
| `PORT` | `8080` | http mode |
| `MCP_AUTH_TOKEN` | – | Required in http mode, ≥ 32 chars (`openssl rand -hex 32`) |
| `PUBLIC_URL` | – | https origin; enables OAuth |
| `OAUTH_ALLOWED_REDIRECT_HOSTS` | `claude.ai,claude.com` | Loopback is always allowed |
| `DEBUG` | `false` | Logs argument names and types, never values |

## Hosted Mode

Run with `MCP_TRANSPORT=http`. The server speaks plain HTTP, so **always put a TLS-terminating proxy in front of it**; never expose the port directly.

```bash
docker build -t mailbox-mcp-server .
docker run --rm -p 127.0.0.1:8080:8080 \
  -e MAILBOX_EMAIL=you@mailbox.org \
  -e MAILBOX_PASSWORD='your-app-password' \
  -e MCP_AUTH_TOKEN="$(openssl rand -hex 32)" \
  mailbox-mcp-server
```

Endpoints: `POST /mcp` (stateless, bearer token required), `GET /health`, and with `PUBLIC_URL` set the OAuth endpoints (`/.well-known/*`, `/register`, `/authorize`, `/token`).

**Claude Code** sends the token as a header:

```bash
claude mcp add --transport http mailbox https://your-host.example/mcp \
  --header "Authorization: Bearer $MCP_AUTH_TOKEN"
```

**claude.ai (web and mobile)** can't send headers, so set `PUBLIC_URL` and add a custom connector for `https://your-host.example/mcp`, leaving the OAuth client fields empty. The client registers itself; you enter `MCP_AUTH_TOKEN` on the consent page.

**How OAuth works.** There is one user, so the login form just asks for `MCP_AUTH_TOKEN`. All OAuth state is HMAC-signed with a key derived from it, so no database is needed. Access tokens last 1 hour, refresh tokens 30 days. Individual tokens can't be revoked: **rotating `MCP_AUTH_TOKEN` invalidates everything at once**. After rotating, remove and re-add claude.ai connectors.

Treat `MCP_AUTH_TOKEN` like your mailbox password. It is never accepted in the URL and never logged.

## Development

```bash
bun run dev           # run from source with reload
bun run test          # unit tests (imapflow, nodemailer, tsdav are mocked)
bun run test:coverage # with coverage thresholds
bun run typecheck     # src and tests
bun run check         # Biome lint + format (fix with `bun run fix`)
```

CI runs `bun audit`, `check`, `build`, `typecheck` and `test:coverage`.

To poke at the server interactively, use the [MCP Inspector](https://github.com/modelcontextprotocol/inspector):

```bash
bun run build
npx @modelcontextprotocol/inspector node --env-file=.env dist/main.js
```

**End-to-end checks.** `bun run test:e2e` drives the built server against a local [GreenMail](https://greenmail-mail-test.github.io/greenmail/) container and refuses to touch any non-localhost host. Run it before upgrading `imapflow`, `mailparser`, `nodemailer` or the MCP SDK. GreenMail needs a test certificate for `127.0.0.1`:

```bash
mkdir -p /tmp/greenmail-tls && cd /tmp/greenmail-tls
openssl req -x509 -newkey rsa:2048 -nodes -keyout key.pem -out cert.pem \
  -days 30 -subj /CN=localhost -addext subjectAltName=IP:127.0.0.1,DNS:localhost
openssl pkcs12 -export -in cert.pem -inkey key.pem -out greenmail.p12 \
  -passout pass:changeit -name greenmail
cd -

docker run --rm -p 3143:3143 -p 3465:3465 -p 3993:3993 \
  -v /tmp/greenmail-tls:/certs:ro \
  -e GREENMAIL_OPTS='-Dgreenmail.setup.test.all -Dgreenmail.hostname=0.0.0.0 -Dgreenmail.users=e2e:e2epass@example.com -Dgreenmail.users.login=email -Dgreenmail.tls.keystore.file=/certs/greenmail.p12 -Dgreenmail.tls.keystore.password=changeit -Dgreenmail.tls.key.password=changeit' \
  greenmail/standalone:2.1.3

bun run build
E2E_CA_FILE=/tmp/greenmail-tls/cert.pem bun run test:e2e
```

## Troubleshooting

- **Authentication fails**: use an app password, and check that IMAP/CalDAV access is enabled for your account.
- **SMTP TLS errors**: use a hostname (not an IP) for `MAILBOX_SMTP_HOST`, and `MAILBOX_SMTP_SECURE=false` for port 587.
- **Every hosted request returns 401**: the client's token doesn't match `MCP_AUTH_TOKEN`.
- **OAuth fails with `invalid_client`**: the token was rotated; remove and re-add the connector. `invalid_client_metadata` on `/register` means the redirect host isn't in `OAUTH_ALLOWED_REDIRECT_HOSTS`.
- **First call after idle is slow**: expected when the host stops idle containers.
- More detail: set `DEBUG=true` (logs go to stderr).

## License

MIT, see LICENSE.
