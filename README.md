# Obsidian MCP
MCP server giving Claude read and write access to an [Obsidian Sync](https://obsidian.md/sync) vault, for use as a claude.ai custom connector.

## How it works
- **Sync client** keeps a local copy of the vault up to date using [Obsidian Headless](https://github.com/obsidianmd/obsidian-headless)
- **MCP server** exposes that copy to Claude over HTTP, authenticating requests with OAuth
- Both run side by side, sharing the vault directory; deployment manifests live in [apps](https://github.com/VWongDev/apps)

## Capabilities
- List, read and search notes
- Resolve links and find broken ones
- Create, append to and overwrite notes inside a writable folder, `000 Inbox/AI/` by default (`WRITE_FOLDER`)

Notes cannot be deleted or moved, and Obsidian's config directory is off limits.

## Configuration
Both images are configured through environment variables.

| Image | Required |
|---|---|
| Server ([`Dockerfile`](Dockerfile)) | `PUBLIC_URL`, `ISSUER_URL`, `AUDIENCE`, `ALLOWED_SUBJECTS` |
| Sync client ([`sync/`](sync)) | `OBSIDIAN_AUTH_TOKEN`, `VAULT_NAME` |

Get an Obsidian auth token by running `npx obsidian-headless login` once locally.

### Authentication
By default the server validates OAuth bearer tokens from `ISSUER_URL` and allows users by subject (`ALLOWED_SUBJECTS`).

Behind [Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/managed-oauth/), Access authenticates users itself and forwards a signed assertion. Set:
- `TOKEN_SOURCE=cloudflare-access`
- `ISSUER_URL` to the team domain, such as `https://team.cloudflareaccess.com`
- `AUDIENCE` to the Access application's audience tag
- `ALLOWED_EMAILS` in place of `ALLOWED_SUBJECTS`

## Development
```sh
direnv allow  # Install tools with Nix
cargo test
```
