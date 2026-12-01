# Cozi: reproducible agent workspaces

Status: Draft · 2026-12-01

## Background

A person, a teammate, and a CI job should be able to start with the same
project setup. They need a pinned harness, project instructions and
integrations, the repositories for the task, and the findings from prior
work. Today the `agent-workspace` skill describes how to assemble that
setup with Git, Nix, and a few shell commands.

A first workspace for a multi-repository project exercises that design.
Its blueprint tracks a Nix flake, an OpenCode launcher, skills, a
repository map, and MCP configuration. Only a subset of its repository
inventory is checked out. Its local Git memory contains revision-specific
findings and open questions across repositories, but neither the blueprint
nor the memory has a configured remote. It demonstrates how one workspace
can use memory. Sharing it between fresh workspaces is the next thing to
prove.

## Reasoning

**Separate what agents act on; share what they know.** Each workspace has
its own checkouts, identity, and harness state. Workspaces of one project
share their setup through the blueprint and their published findings
through the memory.

- **Disposable by design.** A teammate can keep a workspace; CI can create
  one, run a task, and discard it after producing durable outputs. Set up
  only the repositories the task needs and use a Nix binary cache so each
  run can reuse the pinned tools.
- **Predictable paths.** Blueprint authors can write skills, scripts, and
  MCP config for a layout they know will exist. A fresh workspace should
  work without the author's personal skills, config, or harness login.
- **The flake is for agent work.** It pins the harness and tools used by
  agents, skills, and local integrations. Each source repository owns its
  build toolchain and dependencies. A blueprint that fetches a local MCP
  package at launch must pin that package separately for a repeatable run.
- **Memory has two responsibilities.** Cozi handles how memory is located,
  stored, and shared. The blueprint supplies the skills and context that
  tell agents what is worth recording, how to represent and verify it,
  and how to keep the collection useful over time.

## Alternatives considered

- **A repository manager alone.** Tools like `mani` and `mr` cover cloning.
  Cozi also initializes the blueprint environment, prepares task worktrees,
  and connects the memory. Git submodules would couple source revisions to
  the blueprint; Cozi selects or records them per task.
- **One working checkout of memory shared by several workspaces.** Separate
  Git clones give each workspace its own index and unpublished changes.
  Workspaces meet at a remote, which can be a local bare repository for a
  test or a Git service for a team.
- **A new `cozi.toml` format.** The workspace skill and its first workspace already use
  `workspace.toml`. Use that format first so Cozi can initialize an existing
  blueprint without a migration.
- **A Cozi note schema or curation workflow.** Different projects may need
  different representations of knowledge, and storage choice does not
  settle what makes a note useful. Let each blueprint define that practice
  and use Cozi for the infrastructure underneath it.

## Design

### Blueprint and workspace (NORMATIVE)

- A **blueprint** is a Git repository containing the shared specification
  for a project. It includes a repository inventory, a Nix flake and lock,
  harness launchers, and whatever agent context the project needs. It can
  name the project's memory.
- A **workspace** is an initialized checkout of the blueprint. Initialization
  gives it its own state and makes the pinned agent environment and
  configured memory available. Source repositories can be added on demand.
- An **owner** is the person or agent identity that works in the workspace.
  `WORKSPACE_OWNER` comes from local configuration or the runner's
  environment. Concurrent jobs need distinct owner/task branch names for
  any shared source repository they may publish to.
- A **task worktree** is a checkout for one repository in one task, under
  `.worktrees/<task>/<repository>/`. Worktrees use `<owner>/<task>` branches
  and keep the repository names, so sibling checkout paths are predictable.

Cozi creates and works with blueprints, initializes their workspaces,
realizes the blueprint's Nix environment, and manages repository clones,
task worktrees, and memory connections. The blueprint owns harness-specific
launch behavior and project context. Cozi calls the blueprint's launcher
when running a harness. It needs no skills installed to prepare a workspace.
A blueprint can still be initialized by hand using the same conventions.

### Layout (NORMATIVE)

```text
acme/
  workspace.toml              tracked: project inventory and memory location
  flake.nix, flake.lock        tracked: agent toolset
  .envrc                      tracked: optional direnv entry point
  .envrc.local.template       tracked: example local variables
  .gitignore                  tracked
  bin/                        tracked: harness launchers
  AGENTS.md                   tracked: project and workspace instructions
  CLAUDE.md                   tracked, when using Claude Code: @AGENTS.md
  .claude/, .opencode/        tracked as needed: harness config and skills
  .envrc.local                ignored: local identity and credentials
  .home/                      ignored: harness config state, cache, and logins
  .direnv/                    ignored: direnv state
  memory/                     ignored: local checkout of configured Git memory
  repositories/<repository>/ ignored: source base clones
  .worktrees/<task>/<repo>/   ignored: task checkouts
```

The blueprint tells agents where to find memory and how to start a task
without needing the workspace skill. Put harness config and skills where
the selected harness reads them. Use the launcher to start at the workspace
root in the pinned environment with workspace-local `HOME` and `XDG_*`
directories. This keeps personal harness settings out of ordinary runs;
it is not a filesystem or network sandbox.

### Manifest (NORMATIVE)

```toml
[project]
name = "acme"

[memory]
url = "git@github.com:acme/agent-memory.git"

[[repository]]
name = "api"
url = "git@github.com:acme/api.git"
```

`[memory]` is separate from the source inventory. In v1, its URL is a Git
remote and can name a local bare repository. A blueprint can omit the
table. If it does, Cozi cannot restore or share memory from the blueprint
alone. Cozi leaves an existing local memory checkout in place.

### Memory infrastructure and knowledge practice (NORMATIVE)

**Cozi owns the infrastructure.** It resolves a project's configured memory,
makes a snapshot available to the workspace, and supports transferring
changes back to the shared store. It reports the revision the workspace
used. Publication is explicit and uses the caller's authorization; a
failed or conflicting publication leaves the changes recoverable. For Git,
use an independent checkout at `memory/` and keep its entry point available
to ordinary file tools. Do not silently overwrite an existing checkout or
force-push concurrent changes.

**The blueprint owns the knowledge practice.** Its instructions and skills
tell agents how to find and organize notes, distinguish findings from
proposals, decide what deserves to be kept, verify evidence against source,
and periodically correct, merge, or retire notes. They can also say who
reviews changes and what may be published. `memory/README.md` can explain
the local conventions for a Git-backed memory. Cozi does not enforce note
types or frontmatter, decide whether a finding is worth keeping, run
curation, or require a particular review workflow. It honors the storage
and access controls that implement the project's choices.

Git is the first implementation. A filesystem, object store, SQL database,
vector database, or remote service may make sense for other projects. Those
options need different answers for snapshots, updates, and concurrency.
Keep the responsibility boundary now. Wait for a second use case before
committing to a backend interface or a common knowledge format. A vector
index could also be a lookup aid over an existing store.

### CLI draft

Start with a standalone CLI that uses Git and Nix. The original prototype
proposed standard-library Python installed with `uv tool install`. Commands
inside a workspace find its root by walking up to `workspace.toml`.

- `cozi new <path> --name <project>` scaffolds a blueprint, using the
  workspace conventions and a pinned starter flake, and makes its initial
  Git commit. The owner chooses the memory remote and project context.
- `cozi init [<repository>...]` initializes an existing blueprint checkout.
  It prepares the Nix toolset and syncs the configured memory and any
  selected repositories. `cozi clone <blueprint-url> [<path>]` checks out a
  blueprint and initializes it. Accept explicit blueprint and memory
  revisions for replay. If an existing checkout does not match a requested
  revision, report the mismatch and leave it alone. Interactive setup can
  offer to copy the local environment template. CI supplies identity and
  credentials without prompts or a generated secrets file.
- `cozi sync [<repository>...]` clones missing inputs without switching,
  resetting, or pulling existing checkouts. With no source repos selected,
  it only syncs missing memory. Full inventory sync is explicit.
- `cozi worktree add <task> <repository>...` fetches or clones the selected
  repositories and creates their task worktrees. It defaults to each
  remote's default branch, with explicit refs available for replay.
  `cozi worktree remove <task>` refuses dirty worktrees and keeps branches.
- A run starts through `bin/<harness>`. For replay, record the blueprint
  commit and platform, the resolved source commits, and the memory revision.
  Repo build environments, model behavior, credentials, and live services
  have their own inputs and are outside that replay record.
- For the first version, Git can perform explicit memory updates and
  publication. Add `cozi memory` commands for the recurring infrastructure
  operations the first runs demonstrate. An ephemeral run keeps any
  unpublished output recoverable before cleanup, for example as a CI
  artifact when its permissions do not allow publication.

### Verification

Exercise the CLI against temporary workspaces and local bare Git remotes.
Verify that initialization reuses existing checkouts, skips unselected
repositories, and can prepare worktrees at explicit commits. Check that
dirty worktrees remain intact and filled workspaces have a clean blueprint
Git status. Record and replay the same revisions in a fresh workspace.

Start two clean workspaces from the same blueprint. In the first, run the
pinned harness, publish a small memory change, then remove the workspace.
In the second, use only blueprint context to find the note and verify its
evidence. Have two workspaces edit the same note from the same revision;
verify a conflicting publication preserves both attempts for resolution.
An initial Linux CI smoke run should use a trusted Nix binary cache, work
without direnv or personal harness state, and measure time to the first
agent command.

## Open questions

- **Memory commands.** Which operations should Cozi wrap after the Git
  trial, and which work well through Git? Until then, keep Git as the
  publication interface.
- **Startup cost.** Measure clone and Nix setup time before adding repository
  mirrors or remote runner pools. Start with independent clones and the
  runner's configured Nix cache.
- **Software factories.** A factory can prepare its task work using a
  blueprint without making scheduling, review, or worker orchestration
  part of Cozi. Integrate once a factory needs the workspace lifecycle.
