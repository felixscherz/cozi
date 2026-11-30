# cozi: a workspace for people and agents

Status: Draft · 2026-11-30

## Background

I structure every project the same way:
one folder that holds the project's repositories,
an agent memory,
and an `AGENTS.md` that tells agents where things are.
I set that folder up by hand each time,
and nobody else can reproduce it.

cozi makes that folder a thing I can hand out.
A teammate gets the same setup
from one command,
and so does an agent that works on its own.
Then several cozis exist for one project,
mine, a teammate's, one owned by Claude,
and they share what agents learn
through the agent memory.

What exists today:

- `agent-memory` finds the memory
  through the `AGENTS.md` in the folder above the work,
  and calls that folder the workspace.
- `software-factory` assumes the same shape:
  repositories next to each other,
  the workspace `AGENTS.md` naming the memory,
  and per-task worktrees in a sibling folder
  (`.factory-work/`).

Nothing creates or reproduces that folder.

## Reasoning

- **Start small.**
  A POC that is useful for my own projects first,
  then for a teammate,
  then for an agent.
- **One command to a working cozi.**
  Cloning a blueprint
  gives the repositories, the memory,
  and the harness configuration.
- **What is shared is versioned,
  what is personal is not.**
  The setup is the same for everyone;
  identity, credentials, and checkouts belong to one cozi.
- **cozi must work without my skills installed.**
  A teammate gets a cozi,
  not my personal skill collection.
- **Agents in different cozis never step on each other.**
  Each has its own clones, worktrees, and branches;
  the only shared state is the memory's remote,
  which `agent-memory` already merges through git.

## Alternatives considered

- **mani or mr for the repositories.**
  Both clone repositories from a config file.
  Rejected because a cozi needs more than that,
  the memory, the owner, task worktrees, the launchers,
  and wrapping a second tool costs more than the few lines it saves.
- **Git submodules for the repositories.**
  Rejected because submodules pin commits,
  and every repository would be cloned up front.
  A cozi wants the latest default branch, cloned when needed.
- **One memory checkout shared by symlink between cozis on one machine.**
  Rejected because concurrent agents would fight over one git index
  and see each other's half-written files.
  Each cozi clones the memory;
  they meet at the remote.
- **Harness configuration only in `.agents/`.**
  Rejected because harnesses read their own paths
  (`.claude/`, `opencode.jsonc`),
  not `.agents/`.
  The blueprint holds each harness's files where it looks for them.
- **The CLI as a script inside a skill, like `factory`.**
  Rejected because a teammate would need my skills to set up a cozi.
  The CLI is a tool of its own;
  a skill can teach agents about cozis later.
- **The owner in `cozi.toml`.**
  Rejected because `cozi.toml` is shared,
  so every cozi would claim the same owner.
- **"Cozi repository" for the shared git repository.**
  Rejected because "repository" already names the project's code repositories.
  It is the blueprint.

## Design

### Terms (NORMATIVE)

- **Cozi**: one folder that holds everything one owner needs
  to work on one project.
  It is a clone of a blueprint,
  filled by the CLI.
- **Blueprint**: the git repository that versions what all cozis of a project share.
  Every cozi of a project is a clone of the same blueprint.
- **Owner**: who works in a cozi, a person or an agent.
  Set in the cozi's `.envrc`.
- **Repository**: a git repository of the project's code,
  listed in `cozi.toml`
  and cloned into `repositories/`.
- **Memory**: the project's agent memory,
  a git repository of its own,
  named in `cozi.toml`
  and cloned into `memory/`.
- **Task**: a unit of work with a short name,
  such as `fix-login`.
- **Task worktree**: a git worktree of one repository for one task,
  at `.worktrees/<task>/<repository>/`.
- **Launcher**: a script in `bin/` that starts a harness the cozi way.

### Independent of skills (NORMATIVE)

cozi depends on no skill,
and no skill knows about cozi.
A cozi follows the conventions skills already have,
such as naming the memory in `AGENTS.md`
the way `agent-memory` expects,
so a skill works in a cozi
as it works in any project folder.
Where a skill uses a different word,
such as "workspace" in `agent-memory`
or "task workspace" in `software-factory`,
the skill keeps it.

### Layout (NORMATIVE)

```
acme/                        a cozi
  cozi.toml                  tracked
  AGENTS.md                  tracked
  CLAUDE.md                  tracked, contains `@AGENTS.md`
  .envrc.template            tracked
  .gitignore                 tracked
  bin/                       tracked
    claude
    opencode
  .claude/settings.json      tracked, harness configuration
  opencode.jsonc             tracked, harness configuration
  .agents/skills/            tracked, project skills
  .envrc                     ignored: owner and credentials
  memory/                    ignored: clone of the memory
  repositories/              ignored
    repo-1/                  clone of a repository
  .worktrees/                ignored
    fix-login/
      repo-1/                task worktree on branch <owner>/fix-login
```

The tracked files are the blueprint.
The paths `memory/`, `repositories/`, and `.worktrees/` are fixed,
not configured.

### cozi.toml (NORMATIVE)

```toml
[project]
name = "acme"

[memory]
url = "git@github.com:acme/agent-memory.git"

[[repository]]
name = "repo-1"
url = "git@github.com:acme/repo-1.git"

[[repository]]
name = "repo-2"
url = "git@github.com:acme/repo-2.git"
```

- `[project].name` names the project, not the owner.
- `[memory]` is its own table, not a `[[repository]]`.
  A project without a memory leaves it out.
- A repository's `name` is its folder in `repositories/`
  and in a task's worktrees.

### .envrc: owner and credentials (NORMATIVE)

`.envrc.template` is tracked and lists every variable a cozi needs.
`cozi clone` copies it to `.envrc` when that is missing.
`.envrc` is never tracked.

```sh
# Who works in this cozi. Prefixes branch names.
export COZI_OWNER=felix

# Git identity for commits made in this cozi.
export GIT_AUTHOR_NAME=
export GIT_AUTHOR_EMAIL=
export GIT_COMMITTER_NAME="$GIT_AUTHOR_NAME"
export GIT_COMMITTER_EMAIL="$GIT_AUTHOR_EMAIL"

# Credentials. An agent's cozi gets its own, scoped to what it may do.
export GH_TOKEN=

export PATH="$PWD/bin:$PATH"
```

- `.envrc` is plain `export` lines,
  so direnv loads it on `cd`
  and a launcher can source it without direnv.
- An agent's cozi has its own git identity and token,
  so its commits and pull requests show who made them,
  and the token limits what it can do.

### CLI

One command, `cozi`,
a single Python file using only the standard library,
in a repository of its own,
installed with `uv tool install`.
Every command except `new` and `clone`
finds its cozi by walking up from the current folder
to the first `cozi.toml`.

- `cozi new <path> --name <project>`:
  creates a blueprint at `<path>`
  with the tracked files of the layout,
  no repositories and no memory,
  and commits.
  The folder is the first cozi of the project;
  push it to share the blueprint.
- `cozi clone <blueprint-url> [<path>]`:
  clones a blueprint,
  copies `.envrc.template` to `.envrc`,
  then runs `sync`.
  It prints that `.envrc` needs filling in.
- `cozi sync [<repository>...]`:
  clones the memory and the named repositories,
  or every repository when none is named,
  that are not cloned yet.
  It never changes an existing clone,
  so running it twice does nothing the second time.
  It names folders in `repositories/`
  that `cozi.toml` does not list.
- `cozi worktree add <task> <repository>...`:
  clones each repository that is missing,
  fetches it,
  and creates `.worktrees/<task>/<repository>/`
  on a new branch `<owner>/<task>`
  from the remote's default branch.
  It fails, saying to set `COZI_OWNER` in `.envrc`,
  when the owner is not set.
- `cozi worktree remove <task>`:
  removes the task's worktrees.
  It refuses when one has uncommitted changes,
  and keeps the branches.

Every error says how to fix it.

### Launchers

`bin/claude` and `bin/opencode` are thin shells:

```sh
#!/bin/sh
cd "$(dirname "$0")/.." || exit 1
[ -f .envrc ] && . ./.envrc
exec claude "$@"
```

- A launcher starts the harness at the cozi's root,
  so the cozi's harness configuration and `AGENTS.md` apply
  even when the work happens in a task worktree.
- It loads `.envrc`,
  so the owner and credentials are set without direnv.
- It is where cozi-specific behavior goes later,
  such as flags or a default prompt.

### AGENTS.md

`cozi new` writes an `AGENTS.md` that tells an agent:

- the layout and what each folder is for
- that the memory is at `memory/`,
  in the lines `agent-memory` expects,
  when `cozi.toml` names a memory
- to change code only in task worktrees,
  created with `cozi worktree add`,
  never in `repositories/`
- that `.envrc` holds credentials and is never committed or printed

`CLAUDE.md` contains only `@AGENTS.md`,
so Claude Code reads the same instructions.

### Verification

Tests run the CLI as a subprocess against temporary folders,
with local bare repositories as remotes,
so they need no network.
They check behavior a user sees:

- `clone` of a blueprint gives a cozi
  with `.envrc`, the memory, and every repository cloned.
- `sync` run twice changes nothing the second time,
  and a repository added to `cozi.toml` is cloned by the next `sync`.
- `worktree add` creates the task worktree on `<owner>/<task>`,
  and fails with the fix when `COZI_OWNER` is unset.
- `worktree remove` refuses a task worktree with uncommitted changes.
- `git status` in a filled cozi shows no
  `.envrc`, `memory/`, `repositories/`, or `.worktrees/`.

The end-to-end check is by hand:
clone a blueprint into a cozi for an agent,
fill its `.envrc`,
start `bin/claude`,
and ask where the memory is and how to start a task.
It must answer from `AGENTS.md` without searching.

### Not in the POC

- `cozi add-repository`;
  edit `cozi.toml` by hand.
- Updating existing clones (`pull`, `status` across repositories).
- Secret management beyond `.envrc`.
- Running a software factory inside a cozi.

## Open questions

- **How a software factory fits.**
  A factory could be one more folder in a cozi,
  set up through the factory's own options
  (`--repos-root ../repositories`, `--work-root ../.worktrees`),
  so neither has to know about the other.
  Until that is tried,
  the two stay separate.
- **A memory without a remote.**
  Several cozis on one machine
  can share a memory through a local bare repository as the remote.
  The POC treats it like any other `url`;
  whether `new` should create one is open.
