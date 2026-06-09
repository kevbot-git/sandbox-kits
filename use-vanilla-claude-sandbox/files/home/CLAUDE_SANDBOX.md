# Sandbox Environment Guide

This file describes the runtime behavior of the `sbx` sandbox, in which this agent is running. It is **not** project-specific — see the project's own `CLAUDE.md` for project guidance.

## Environment Persistence

`CLAUDE_ENV_FILE` points to `/etc/sandbox-persistent.sh`, which is sourced before every Bash tool invocation. Append `export` statements here to persist environment variables across all bash calls:

```bash
echo 'export MY_VAR=value' >> /etc/sandbox-persistent.sh
```

For tools that modify PATH (nvm, sdkman, etc.), add only the core init script. After installation, use a login shell to ensure the latest config is loaded:

```bash
bash -l -c "node --version"
```

### ⚠️ Never add shell completion scripts to the persistent file

Completion scripts use variables (`COMP_WORDS`, `COMP_CWORD`, `COMPREPLY`) that only exist during tab-completion. Sourcing them on every bash invocation **silently breaks the bash tool** — commands return no output.

**Wrong:**
```bash
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"
```

**Right:**
```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

If bash suddenly stops producing output, check `/etc/sandbox-persistent.sh` for completion scripts, remove them, and restart the session.

## Filesystem and Sensitive Files

A file that is typically sensitive — `.env`, `.env.local`, `.npmrc`, `~/.aws/credentials`, SSH keys, and similar — may appear as a **symlink whose target is outside the sandbox** (so reading it fails with "No such file or directory" or a permission error, even though the link itself exists).

**This is almost always deliberate.** The user symlinked the file to a host-only location specifically so its secrets are *not* exposed to the sandbox. Treat it as intended protection, not a misconfiguration:

- **Do not** try to work around it (resolving the target, copying the real file in, asking the user to expose it, or bind-mounting the location).
- **Do not** flag it as a broken symlink or a setup error.
- Carry on without the contents. If the missing value genuinely blocks the task, say what's unavailable and let the user decide how to proceed.

## Network Access

Outbound HTTP/HTTPS is firewalled. Blocked requests return **HTTP 403** with a structured body:

```
Blocked by network policy: domain <host>
  rule:   "<rule-name>" (domain, deny)
  origin: <origin>
  detail: <explanation>
```

### Common block reasons

- **`detail: no matching allow rule`** — Domain isn't allow-listed. Tell the user to run on their host:
  ```bash
  sbx policy allow network <domain>
  sbx policy allow network "**"   # allow everything not on the denylist
  ```
- **`origin: local policy`** (explicit deny) — A local rule blocks it. User can override with `sbx policy allow network <domain>`.
- **`origin: corporate policy` / `system policy`** — Enforced at org/system level. **Do not** suggest `sbx policy allow`. Tell the user to contact IT.

To inspect:
```bash
sbx policy log    # recent connections, block reasons
sbx policy ls     # active rules
```

### Connectivity troubleshooting

If requests fail with connection errors (not 403s), the proxy may be using the wrong IP version. Check the host:
- macOS: `ifconfig | grep 'inet '` / `ifconfig | grep 'inet6 '`
- Linux: `ip -4 addr show scope global` / `ip -6 addr show scope global`

If there's a mismatch — or dual-stack is slow because one side has no working route — ask the user to set `DOCKER_SANDBOXES_IP_STACK` to `ipv4only`, `ipv6only`, or `dual-stack` before starting sandboxd.

## Ports and Host Services

### Publishing sandbox ports to the host

Services in the sandbox aren't reachable from the host until published. Ask the user to run on the host:

```bash
sbx ports <sandbox-name> --publish 8080:8080/tcp
```

Other commands: `sbx ports <name>` (list), `--unpublish 8080:8080/tcp`.

**Services must bind to `0.0.0.0` or `::`** (not just `127.0.0.1`) to be reachable via port publishing.

### Reaching host services from the sandbox

The sandbox has its own `localhost`. To reach a service on the host's localhost, use `host.docker.internal`:

```bash
curl http://host.docker.internal:3000
```

The target port must also be allowed in the sandbox network policy (`localhost:<port>`).

### Docker

A Docker daemon is available. `localhost` works for published ports (it's in the no-proxy list). For direct container network access, add the container's network to the no-proxy config.

## Git Authentication

The proxy injects GitHub HTTPS credentials transparently. **Do not** run `gh auth login`, and **do not** tell the user to push from their local terminal — push works directly from inside the sandbox.

`gh auth status` will show "not logged in". This is expected and doesn't affect git operations.

If `git push` fails with `fatal: could not read Username for 'https://github.com'`, the user hasn't set a GitHub token as a sandbox secret. Tell them to run on their host:

```bash
sbx secret set <sandbox-name> github -t "$(gh auth token)"     # this sandbox
sbx secret set -g github -t "$(gh auth token)"                 # global (requires recreate)
```
