# Development

Working on the factory in a Docker Sandbox (`sbx`), from `sbxenv.yaml`. The
Dev Container in `.devcontainer/` is the alternative; see
[`docs/INSTALL.md`](docs/INSTALL.md) for both.

Run everything below on the host, from the repo root.

## Once

Install the `sbx` CLI (see the
[Docker Sandboxes docs](https://docs.docker.com/ai/sandboxes/)), then:

```sh
sbx login                                       # choose Balanced or Open
sbx secret set github --command 'gh auth token' # gh in the sandbox; the token stays on the host
sbx setup ssh                                   # adds a <name>.sbx host to ~/.ssh/config
```

Claude Code signs in through sbx: run `/login` in the sandbox's Claude Code
the first time, and sbx keeps the login on the host for every sandbox.

## Plan and create

```sh
sbx env plan     # preview what creating the sandbox would set up
sbx env run      # create it (first time, asks for approval) and attach to Claude Code
```

Both also read your personal defaults from `~/.sbxenv.yaml`, if you have one
(a dotfiles kit, say); this repo's `sbxenv.yaml` wins where they differ. For
extras only for this repo, add a git-ignored `sbxenv.local.yaml` and name all
the files, since naming any skips `~/.sbxenv.yaml`:

```sh
sbx env plan ~/.sbxenv.yaml sbxenv.yaml sbxenv.local.yaml
sbx env run  ~/.sbxenv.yaml sbxenv.yaml sbxenv.local.yaml
```

`sbx env run -d` creates or starts the sandbox without attaching.

## Open VS Code in the sandbox

The repo is mounted at the same path inside the sandbox, so:

```sh
code --remote ssh-remote+agentic-software-factory.sbx "$PWD"
```

This needs VS Code's Remote - SSH extension, and the sandbox running
(`sbx env run -d`). `ssh agentic-software-factory.sbx` gives a plain shell.

From a VS Code window on the host, **Terminal** > **Run Task...** >
**Docker Sandbox: start and connect** does the same in one go: it starts the
sandbox (creating it the first time), runs `sbx setup ssh`, then opens the
remote window. There are also tasks to plan, attach Claude Code, stop and
delete.

The board is published at <http://127.0.0.1:4173/>.

## Day to day

```sh
sbx ls                                  # list sandboxes and their state
sbx env exec -- bash                    # a shell in the sandbox
sbx stop agentic-software-factory       # stop it, keeping its state
sbx env rm                              # delete it (the repo stays: it's mounted)
```

If you named files for `sbx env run`, name the same ones for `sbx env exec`
and `sbx env rm`.
