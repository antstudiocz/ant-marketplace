# Dokploy authentication

## Use the saved credentials

- Use `~/.config/dokploy/secrets.env` (or `%USERPROFILE%\.config\dokploy\secrets.env` on Windows) in the current user's persistent local environment for every repository and stack. It holds one `DOKPLOY_URL` and `DOKPLOY_API_KEY` pair using plain `KEY=value` lines (no `export`, no trailing slash or `/api` suffix on `DOKPLOY_URL`). Each user uses their own personal key. Keep the file outside the repository and shared workspace.
- Load the pair automatically when the task needs authenticated access. On POSIX hosts, check that the path is user-controlled and the file is a regular file owned by the current user with mode `0600`. Stop on unexpected symlinks or unsafe ownership or permissions. Parse the expected dotenv assignments as data in the local process that needs them. Never source or evaluate the file, and stop on ambiguous assignments or invalid values. Keep keys out of prompts, tool results, command literals and arguments, logs, screenshots, and repository files.
- Use the panel specified by the task, or the saved URL when the task leaves the panel unspecified. The panel is the control plane and may differ from the deployment server. Verify the HTTPS origin before sending any key, and send a saved key only to its associated origin. If the pair is incomplete, establish the association before using the key. Confirm the intended organization from trusted task context, a signed-in panel, or the scoped read below. Preserve a saved pair for a different panel unless the user authorized replacing it.
- Use a local client that consumes the key privately and prevents authenticated redirects. For the REST API, send `x-api-key` over TLS using `curl` or an HTTP client with an explicit standard `User-Agent`; avoid bare Python `urllib` defaults (`Python-urllib`), which Cloudflare rejects with `403` (error `1010`). If using a CLI or MCP client, verify its version's credential inputs and pass the pair privately with the required names. The credential file is the shared input for the skill, and the client may need explicit mapping. Avoid a second persisted credential store.
- Start with the smallest documented read relevant to the task: `GET /api/server.all` for target servers, `GET /api/destination.all` for configured S3/R2 backup destinations, `GET /api/registry.all` for shared registries, or `GET /api/project.all` for project discovery. Note that `project.all` returns summary records where fields such as `dockerImage`, `memoryLimit`, `cpuLimit`, and `backups` may be omitted or `null`; always verify full target configuration through the detail endpoints (`GET /api/application.one?applicationId=...`, `GET /api/postgres.one?postgresId=...`, `GET /api/compose.one?composeId=...`). Inspect only the fields required and return sanitized results. A successful expected response verifies only that operation and the scope it actually shows. An empty or unrelated result leaves access to the required target unverified. Access for a later operation requires its own verification and authority.
- Treat `401` as an authentication failure and check the panel and key association. On `403` or a web application firewall (WAF) denial, stop using that API path. Check available evidence about the panel, organization, permissions, and source of the denial. A `403` alone does not establish key expiry. Transport failures, redirects, and incompatible responses leave access unverified.

## Use an authorized dashboard session

- If a WAF blocks the API or API access is unavailable, continue through the normal dashboard controls only if the user specifically authorized that UI path and the signed-in account has permission for the operation on the verified target. Use that session independently of the API key. Honor any target or account permission denial that applies to the operation.
- Do not retry a denied request through a different origin, identity, network, or browser request. Use supported dashboard controls without replaying API calls, extracting session credentials, or using the browser as an API proxy. If dashboard access is unavailable or the operation is denied, keep the affected step pending until the legitimate access path is available.

## First-time setup without browser tools

- When `~/.config/dokploy/secrets.env` is missing and no authorized browser tool is available (for example in a plain CLI session), guide the user to create their personal key directly in Dokploy under **Settings → Profile → API/CLI Keys** (`/dashboard/settings/profile`) and save it locally without pasting the key into chat:

  ```bash
  mkdir -p ~/.config/dokploy && chmod 700 ~/.config/dokploy
  # Create ~/.config/dokploy/secrets.env with mode 0600 containing:
  # DOKPLOY_URL=https://your-dokploy-panel.example.com
  # DOKPLOY_API_KEY=<your-personal-api-key>
  chmod 600 ~/.config/dokploy/secrets.env
  ```

- On Windows, use `%USERPROFILE%\.config\dokploy\secrets.env` restricted to the current user account. Resume with the read-only verification check above once the user confirms the file is saved.

## Recover missing credentials in the browser

- If no key is saved for the intended panel, or the user authorized replacing a key confirmed to be unusable, open that exact verified panel in the user's authorized browser session. Use **Settings → Profile → API/CLI Keys** (`/dashboard/settings/profile`) and confirm the account and organization. API access still needs the read check above.
- Reuse an existing least-privilege API key only if Dokploy legitimately exposes it and the host can transfer it into the intended local environment without exposing it in browser captures, clipboard output, tool arguments or responses, or chat. Check that capability before exposing the key. Use only supported browser and secret handling tools. Never extract session cookies, browser storage, hidden app state, or a masked token.
- When the user has authorized saving an existing usable key for this panel, verify the candidate and save it automatically with the procedure below. Reuse prior authorization within its scope. If the key is masked, the session is unavailable, or the host lacks a private transfer path, hand off secure entry into the same file and resume validation from there. Keep the affected operation pending while access is unavailable or unverified.
- If a new key, key replacement, or changed permissions are needed, state which step is needed and follow the user's authority and any host confirmation or handoff at the action. Use only the access required for the task. Never regenerate or revoke a key, change permissions, or widen scope to recover access without specific authority.

## Save the verified pair privately

- Use a local operation that receives the key privately and writes only the `DOKPLOY_URL` and `DOKPLOY_API_KEY` assignments, preserving unrelated entries and their values. Verify the directory and any existing file are user-owned with no unexpected symlinks, and keep the `dokploy` directory user-only with mode `0700`. Never overwrite a path that fails these checks.
- Create a temporary file in that directory with mode `0600` from creation, then replace the destination atomically. Avoid overwriting a file that changed since it was read and remove the temporary file if the write fails. Verify the final location and permissions without displaying its contents. Report whether the key was reused, saved, or still needs secure entry and which Dokploy access was established.

## Primary references

- [Dokploy API and authentication](https://docs.dokploy.com/docs/api)
- [Dokploy MCP credentials and permissions](https://docs.dokploy.com/docs/core/mcp)
