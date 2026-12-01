# Configuration layers

Status: Draft · 2026-12-01

## Decision

A harness started in a workspace sees two layers of configuration:

1. **The blueprint**:
   the toolset, instructions, skills, harness settings, and MCP servers
   that every workspace of the project shares.
   It is the guaranteed baseline.
2. **The owner's own setup**:
   whatever the harness finds in the owner's home folder,
   environment, and the folders above the workspace,
   such as personal skills, a global `AGENTS.md`, or harness logins.
   It is allowed, and adds to the baseline.

Cozi does not hide the owner's setup from the harness.
Launchers run the harness with the pinned toolset at the workspace root,
and with the owner's own `HOME`.

## Why

Hiding the owner's setup only works if it is complete,
and it cannot be made complete from the outside.
An earlier design gave each workspace its own home folder
(`HOME` and every `XDG_*` variable pointing into `.home/`).
It still leaked:

- Claude Code loads `CLAUDE.md` and `AGENTS.md` from every folder above the workspace,
  which needed an exclude list built by the launcher.
- opencode v2 loads `opencode.json`, `.opencode/`, `.claude/`, and `.agents/`
  from every folder above the workspace up to the filesystem root,
  so the owner's `~/.agents/skills/` and `~/.opencode/` reached every workspace below their home folder.
  It has no setting to stop this
  short of turning off the workspace's own config too.
- Environment variables such as `CLAUDE_CONFIG_DIR` or `OPENCODE_CONFIG_DIR`
  can point a harness back at the owner's folders.

Every harness release can add a config location,
so partial isolation gives a false sense of a guarantee.
Real isolation needs a filesystem view the harness cannot see past,
a sandbox, which is a non-goal (see [the vision](../vision.md)).

Meanwhile the separate home folder had real costs:
a separate harness login per workspace,
no `~/.gitconfig` or SSH keys inside the harness,
and a port per workspace for opencode's background server.

Personal configuration is also useful.
Owners keep their own skills and preferences in every project,
the same way git layers repository config on top of global config.

## Where reproducibility comes from

- **On servers, by construction.**
  A CI runner or a pod built from the blueprint has no owner's setup,
  so it runs exactly the baseline.
  This is the place where an agent's starting point must be repeatable.
- **On people's machines, by the baseline.**
  Everyone gets at least the blueprint,
  and the pinned toolset means everyone runs the same harness versions.
  What an owner adds on top is theirs.

## What this asks of blueprint authors

- **Put everything the project needs in the blueprint.**
  A workspace must work for a teammate with no personal setup,
  and for a server that has none.
  Never rely on a skill, MCP server, or setting from the author's own home.
- **Do not rely on the absence of personal configuration.**
  A personal skill or instruction file may add to or contradict the blueprint's.
  Project instructions should state what is specific to the project;
  harnesses generally give project configuration precedence over global configuration.
- **Test the baseline where it runs alone.**
  CI that starts a harness from a fresh blueprint checkout
  is the check that the blueprint is complete.

## Consequences for the workspace

- No `.home/` folder.
  The harnesses use the owner's home, configuration, and logins.
- Launchers keep only what the environment needs:
  the pinned toolset on `PATH`, `.envrc.local` loaded, the workspace root as the working folder.
- **Harness processes are per workspace, even when the home is shared.**
  The layers are about configuration;
  the environment layer (pinned binaries, `PATH`, `.envrc.local`)
  must still apply to every process that runs an agent's tools.
  opencode v2 normally attaches every client to one background server per home,
  whose binary and environment are fixed by whoever started it first,
  which can be the desktop app or another workspace.
  So `bin/opencode` runs `opencode --standalone`:
  a private server, started by the launcher with the workspace's environment,
  that ends with the client.
  No port to assign, and sessions still land in the owner's session history.
  The cost: no second client can attach to a running workspace session,
  and opencode's service features (such as remote access) are not available from a workspace.
- Identity and credentials for an agent's workspace
  still come from `.envrc.local` or the runner's environment,
  since a server has no owner's home to log in from.
