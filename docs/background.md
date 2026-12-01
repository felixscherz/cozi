# Background

What we already know before Cozi has a line of code.
It collects two sources:
the `agent-workspace` skill,
which describes by hand what Cozi should automate,
and design notes and lessons from earlier experiments with agent setups.
The design itself is in [specs/cozi.md](specs/cozi.md);
this file is the material it draws on.

## The idea

Devcontainers for agents,
or Nix for workspaces.
A team keeps a reproducible environment around
and spawns one instance of it for every agent that has work to do.
The environment knows all of the project's repositories
and clones them on demand.

**Reproducibility comes first**:
spinning up, or recreating later, exactly the same environment.
Isolation (sandboxing, network limits) is secondary for now.

## Three layers

A workspace has three layers.
They change at different speeds and for different reasons,
which is why they are worth keeping apart.

| Layer | Holds | Shared (blueprint) | Own (git-ignored) | Changes |
| --- | --- | --- | --- | --- |
| **Environment** | harnesses, tools, and how a harness starts inside them | `flake.nix`, `flake.lock`, `.envrc`, `bin/` | none | rarely, for the whole project |
| **Repositories** | the repository inventory, the memory location, per-task checkouts | `workspace.toml` | `memory/`, `repositories/`, `.worktrees/` | per task; checkouts are disposable |
| **Agent context** | what agents are told and what they may reach: instructions, harness config, skills, MCP servers, identity, credentials | `AGENTS.md`, `CLAUDE.md`, `.claude/`, `.opencode/`, `.envrc.local.template` | `.envrc.local`, `.home/` | as the project's way of working changes |

Plain devcontainers cover the environment layer only.
The agent context layer is what makes this an *agent* workspace.

The general shape is **spec → template → instance**:
specs live in a team repository,
a build step turns them into cached templates,
and each agent gets a throwaway instance.
The recipe to recreate an agent's environment exactly is
the flake lock, the repository refs, and the agent context files.

## What is different for agents

- **Spawn speed matters most.**
  If an instance takes minutes, people reuse dirty ones.
- **An instance ends in something durable**
  (a pushed branch, a pull request, a memory note),
  then gets destroyed.
  Cleanup belongs in the design from day one.
- **The agent can extend its own workspace mid-task**,
  for example by adding a repository it turns out to need.
- **The harness runs inside the environment**,
  so every shell command the agent runs inherits it
  and cannot fall back to whatever is on the host.
- **The workspace explains itself.**
  An agent working in it has no workspace skill loaded,
  so its `AGENTS.md` and `memory/README.md` must be complete.

## What the `agent-workspace` skill does today

The skill is the manual version of Cozi.
An agent follows it to create, join, sync, and change workspaces.

- **Terms**:
  a *workspace* is an initialized checkout of a *blueprint*,
  the git repository that versions what every workspace of a project shares.
  The *owner* (a person or an agent) is named by `WORKSPACE_OWNER` in `.envrc.local`.
- **Fixed paths**:
  `memory/`, `repositories/`, `.worktrees/<task>/<repo>/`, and `.home/`,
  so skills, scripts, and MCP config can rely on them across workspaces.
- **Task worktrees** sit at `.worktrees/<task>/<repository>/`
  on the branch `<owner>/<task>`,
  and keep the repository names so relative paths like `../other-repo` still resolve.
- **Launchers** in `bin/` start a harness at the workspace root
  with `.envrc.local` loaded, the toolset on `PATH`, and `.home/` as `HOME`.
- **Create**: copy the templates, fill in the placeholders,
  `git add -A`, `nix flake lock`, commit, optionally set up the memory, then join.
- **Join**: clone the blueprint, copy `.envrc.local.template` to `.envrc.local`,
  sync, log in to each harness once through its launcher.
- **Sync**: clone the configured memory and the selected repositories that are missing.
  Never touch an existing clone; it may hold someone's work.
- **Disposable runs**: start from a known blueprint commit,
  supply owner, identity, and scoped credentials without prompts,
  clone only what the task needs,
  and publish or export the results before throwing the workspace away.
- **Rules**: never read, print, or commit `.envrc.local` or `.home/`;
  the owner is never in the blueprint;
  never point two workspaces at one clone, they meet at the remotes.

## Lessons about Nix

- `flake.lock` pins every input by hash.
  A Dockerfile is not reproducible (`apt-get update` drifts), only the built image is.
- A binary cache makes everything after the first build fast.
  Without one, the first build of Claude Code and opencode took about seven minutes.
- An OCI image can be built from the same flake later
  (`dockerTools`, nix2container), so isolation stays possible.
- Nix only sees files git tracks:
  `git add` a new `flake.nix` before `nix flake lock`.
- Do not package every Python or npm dependency in Nix.
  Nix provides the toolchain the agent needs;
  each repository owns its build toolchain and lockfiles.
- macOS and Linux behave differently for some packages.
  Test both early.
- Raw Nix is a learning curve for a team.
  devenv.sh and Flox are friendlier layers on top.
- Nix does not cover secrets, running services, or network access.
  Keep those explicit.

### Harnesses

- [numtide/llm-agents.nix](https://github.com/numtide/llm-agents.nix)
  packages coding agents and updates them daily,
  which avoids nixpkgs lagging behind fast harness releases.
  It ships `claude-code`, `opencode` (v1), and `opencode2` (v2, binary named `opencode2`).
- **Pin the harness.**
  A new harness release can change agent behaviour as much as a new language version.
  Updating harnesses is a blueprint change:
  `nix flake update`, commit `flake.lock`, others pull.
- Disable self-updates in the devShell
  (`DISABLE_AUTOUPDATER=1`, `OPENCODE_DISABLE_AUTOUPDATE=1`).

### Isolating the harness from the owner's config (dropped)

The skill tried this, and Cozi drops it:
partial isolation leaked through opencode's config search,
and full isolation is a sandbox.
See [configuration layers](specs/layers.md) for the decision.
What the skill does and what was learned:

Pinning binaries is not enough:
the owner's global config, skills, and instruction files would still leak in.
The launchers set `HOME` and every `XDG_*` variable into `.home/`.
Verified per harness:

- opencode reads its global config, `AGENTS.md`, and skills
  from `$XDG_CONFIG_HOME` and `$HOME`.
  A shell that sets `XDG_CONFIG_HOME` explicitly
  makes overriding `HOME` alone insufficient.
- opencode was believed to stop at the git root.
  That is wrong for its config:
  it loads `opencode.json`, `.opencode/`, `.claude/`, and `.agents/` from every folder above the workspace,
  including the owner's `~/.opencode/` and `~/.agents/skills/`.
- Claude Code loads `CLAUDE.md` and `AGENTS.md` from **every** folder above its working folder,
  past the git root.
  The `claudeMdExcludes` setting blocks them;
  the launcher lists every ancestor's files and passes them with `--settings`.
- Both harnesses read project skills from `.claude/skills/`,
  so a blueprint keeps one copy for both.
- opencode runs one background server per home,
  and every home defaults to the same port,
  so each workspace needs its own port.
- The cost: each workspace logs in once, always through its launcher,
  and the harness does not see the owner's `~/.gitconfig`.

This keeps personal settings out of runs.
It is not a filesystem or network sandbox.

## Memory

A project memory is a folder of Markdown notes
that every agent working on a project reads and writes.
Its readers are other agents, not people.

- **Separate what agents act on, share what they know.**
  It grew out of per-agent state (one folder per agent or responsibility),
  which hid knowledge:
  what one agent learns about a component matters to the others too.
- **Separate from docs.**
  Docs are for people;
  memory holds dead ends, guesses, and explorations.
  Distilling memory into docs is a separate step.
- **Git, small files, commit to main.**
  Small notes merge cleanly.
- **Write what cost effort to find and what the code does not tell.**
  The code is the truth;
  verify a note before relying on it, and fix it in place when wrong.
- **Dreaming**: periodically verify, merge, link, and forget notes.

For Cozi this splits into two responsibilities:
Cozi owns where memory lives and how it is shared,
the blueprint owns what is worth writing down and how notes are kept useful.

## Related ideas

- **Software factories**:
  an orchestrator and workers coordinating through a board of tasks
  and a shared memory,
  with code worked on in one workspace per task.
  A factory is a consumer of workspaces:
  it needs a task workspace created and removed for every task,
  and Cozi could provide that lifecycle without taking on scheduling or review.
  A factory has been described as a *team-level harness*,
  which needs, hosted and shared,
  everything that usually sits on one developer's machine.
- **A context engine**:
  a gateway that gives agents project-, team-, and org-wide context
  (repositories, the git forge, deployments, telemetry, docs, memory)
  over a CLI or MCP.
  Overlaps with the agent context layer; a possible later direction.

## Earlier attempts and what carried over

- **Strands** were a home folder per piece of work spanning several repositories,
  with `STATUS.md`, a journal, and worktrees of the source repos.
  Dropped as a tool for a problem agents already handle with a bit of process.
  What carried over:
  worktrees that keep the repository names,
  and an `AGENTS.md` that explains the folder on its own.
  The risk to remember:
  durable notes and disposable checkouts in one folder
  leave stale worktrees behind without a clean close.
- **Persistent agents** were long-lived agents organized like a small team,
  each a folder of role, status, journal, and inbox.
  What carried over:
  the state persists, not the agent;
  every handoff is a file a person can read;
  a person stays the throttle, because fan-out produces more than one can review.

## Prior art

devcontainer.json, devenv.sh, Flox,
Dagger container-use (a container and git branch per agent),
sandbox platforms like E2B and Daytona,
cloud environments in Codex and Claude Code (setup scripts and caching),
and repository managers like `mani` and `mr`.

## Still open from the notes

- A first real workspace created with the current skill.
- Whether direnv's `use flake` works well in a workspace,
  and whether nix-direnv is worth adding for caching.
- A minimal first loop:
  a manifest of repositories and devShells,
  a mirror cache for the repositories,
  and `spawn`, `add-repo`, and `destroy`, local only.
  Leave remote pools and isolation out until that loop feels good.
