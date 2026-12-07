# Installing the factory

The factory is a Claude Code plugin, published from this repo as the
`agentic-software-factory` marketplace. Nothing is installed into the repos it
works on.

## What the environment needs

Run the factory inside a sandbox: a Docker Sandbox (sbx) or a Dev Container.
The guard script refuses to run jobs on the host unless you opt out.

| Needed | Why |
|---|---|
| Claude Code, signed in | Runs the orchestrator and agents. |
| `git`, `gh` (authenticated), `jq`, Bash, coreutils | The guard script uses nothing else. |
| `python3`, `node` or `busybox` (optional) | Serves the board on `localhost`. Without one, the board opens from disk, which only works where your browser can see the repo's files (a local clone or a bind mount). |

The GitHub token needs access to the target repo only, with contents, issues
and pull requests. Keep it in the environment, never in a file.

### Dev Containers without VS Code

`devcontainer.json` is an open standard ([containers.dev](https://containers.dev)),
not a VS Code feature. Any of these can start the container from it:

- **The `devcontainer` CLI** (`npm install -g @devcontainers/cli`):

  ```
  devcontainer up --workspace-folder .
  devcontainer exec --workspace-folder . claude --permission-mode auto
  ```

  It bind-mounts the repo, so the board also opens from disk.
- **DevPod** (`devpod up .`) gives the container an SSH host. Tools that can
  run agents over SSH can then run Claude Code inside the container.
- **VS Code or Codespaces**, which read the file directly.

Tools that don't read `devcontainer.json` (for example agent environments
that run agents in local worktrees) can still use the container. Start it
with one of the above, then run Claude Code inside it through
`devcontainer exec` or the SSH host. Don't run the factory's agents directly
on the host: the guard script refuses unless you opt out.

This repo's own `.devcontainer/` has everything needed to work on and
dogfood the factory.

### Docker Sandboxes (sbx), for this repo

[Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) run each sandbox in
a microVM with its own kernel, deny network by default, and keep credentials
on the host behind a proxy. `sbxenv.yaml` sets one up with the same tools as
the Dev Container, through the kit in `.sbx/`. It needs the `sbx` CLI (not
Docker Desktop) and `sbx login`; [`DEVELOPMENT.md`](../DEVELOPMENT.md) has the
commands, including opening VS Code over Remote-SSH.

The sandbox gets the network policy you chose at `sbx login`, with no
rules of its own added. Setting it up needs Balanced or Open: Locked down
blocks GitHub and the package registries.

Claude Code signs in through sbx, not with `CLAUDE_CODE_OAUTH_TOKEN`: run
`/login` in a sandbox's Claude Code once, and sbx keeps the login on the host
as its global `anthropic` secret (see `sbx secret ls`). Every sandbox is then
signed in, and only a stand-in token enters the VM. Give it GitHub once with
`sbx secret set github --command 'gh auth token'`; that token stays on the
host. The repo is mounted at the same path as on the host, so edits show up
on both sides at once.

`sbxenv.yaml` and `.sbx/` are mounted read-only, since they say what the next
create runs. The VM enforces that, not the host: root in the sandbox can
remount them, so review changes to them before recreating it.

## Install

### Once, interactively

```
/plugin marketplace add ChristopherBull/agentic-software-factory
/plugin install factory@agentic-software-factory
```

### For every container, from your dotfiles

Add the marketplace and enable the plugin in the `~/.claude/settings.json`
your dotfiles install:

```jsonc
{
  "extraKnownMarketplaces": {
    "agentic-software-factory": {
      "source": { "source": "github", "repo": "ChristopherBull/agentic-software-factory" }
    }
  },
  "enabledPlugins": { "factory@agentic-software-factory": true }
}
```

## Enabled everywhere, or per project?

| | Everywhere (user settings) | Per project |
|---|---|---|
| How | `enabledPlugins` in `~/.claude/settings.json`, as above | Install it, leave it disabled at user scope, and set `enabledPlugins` in the project's uncommitted `.claude/settings.local.json` |
| Setup per repo | None: `/factory run` adopts the repo the first time | One line per repo |
| Cost | The plugin's skill and agent descriptions are loaded into every session, and its agents appear in every project's agent list | None outside the projects that use it |

Both work the same once enabled. Choose "everywhere" if you use the factory in
most repos, and "per project" if you use it in a few.

## Updates and pinning

- **Third-party marketplaces don't auto-update by default.** Turn it on under
  **Marketplaces** in `/plugin`, or update by hand.
- **Pinning:** while experimenting, pin a tag or commit with the marketplace
  source's `ref` (e.g. `"ref": "v0.1.0"`). Switch to tracking `main` once it's
  stable.

## Running unattended

Start Claude Code in the container in **auto mode**, where a classifier
reviews each action instead of prompting you:

```
claude --permission-mode auto
```

Auto mode can't be set from a project's settings, so pass the flag, or set
`"permissions": {"defaultMode": "auto"}` in the container's
`~/.claude/settings.json`.

If something interrupts a run (a prompt, or an action auto mode denies, which
usually surfaces as an escalated or parked job), tune the permissions rather
than loosening them wholesale:

1. Find what was blocked: the prompt itself, or the job's history on the
   board.
2. If it's something the factory should always be allowed to do, add a narrow
   rule to `permissions.allow` in the container's `~/.claude/settings.json`,
   e.g. `"Bash(git -C * push *)"`. If it should never happen, add it to
   `permissions.deny`.
3. Run again, and repeat until runs finish without interruptions.

`bypassPermissions` skips all of this, but it removes every check. Keep it as
a last resort for a fully isolated, disposable container, run as a non-root
user. See `skills/factory/references/claude-code.md` for details.

## First run

In the repo you want the factory to work on:

```
/factory run
```

The first run adopts the repo. It detects the base branch, the checks command,
the conventions and a parallel limit for your plan, and asks you to confirm
them once. After that, label issues `factory` (or run `/factory
<description>`), and watch progress with `/factory board`.
