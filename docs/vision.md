# Vision

## North star

A blueprint on GitHub is all it takes to stand up an agent workspace.
A new teammate installs Cozi, initializes the team's blueprint,
and works in the same setup as everyone else.
An agent deployed in Kubernetes starts, runs Cozi,
and begins its task from that same defined starting point.

## What Cozi is

Cozi is a **convention first and a tool second**.
The convention says what a blueprint contains
and how it becomes a working workspace.
It should be clear enough
that an agent reading the spec could initialize a blueprint by hand.
The `cozi` CLI makes that one fast, repeatable command,
but the lasting value is the way of thinking about the problem:
an agent's starting point is something you declare, version, and share,
not something you assemble by hand.

Cozi's responsibility is one step:
**take a blueprint and initialize it into a working workspace.**
Everything an agent does after that starting point is outside Cozi.

## Who it is for, in order

1. **Me, across my projects.**
   One blueprint per project,
   so starting work on any of them is the same command
   and lands in the same kind of workspace.
2. **Project teams.**
   A team shares one blueprint,
   so everyone runs the same harnesses, tools, and agent context,
   and onboarding is installing Cozi and initializing the blueprint.
3. **Agents on servers.**
   CI jobs and agents deployed in Kubernetes
   create a workspace from a blueprint at startup,
   work from it, publish their results, and are thrown away.

Each stage must work before the next one gets attention,
but design choices should not block the later ones.

## Principles

- **The blueprint is the baseline; owners layer on top.**
  Every workspace gets the blueprint's harness versions, tools,
  instructions, skills, settings, and MCP servers.
  On a person's machine, their own setup adds to that:
  personal skills, preferences, and logins keep working.
  On a server there is no personal setup,
  so an agent there starts from exactly the blueprint.
  See [configuration layers](specs/layers.md).
- **Speed wins.**
  When fast startup and exact reproducibility pull apart,
  pick the faster option and make the trade-off visible.
  A workspace that takes minutes to stand up
  gets reused dirty instead of recreated,
  which loses reproducibility anyway.
- **Build once, start fast.**
  The blueprint's flake is the source of truth for the environment,
  but a server should not build it at startup.
  The same flake builds a container image ahead of time,
  so an agent in a pod starts from a ready environment
  and Cozi only has to clone repositories and create task worktrees.
  On a laptop, a Nix binary cache plays the same role.
- **Declared, not assembled.**
  Everything a workspace needs that can be shared lives in the blueprint.
  What belongs to one owner (identity, credentials, logins) stays out of it.
- **Same blueprint everywhere.**
  A laptop, a teammate's machine, a CI runner, and a pod
  initialize the same blueprint the same way.
  Nothing in the convention assumes an interactive person.
- **Small surface.**
  Prefer plain files, Git, and Nix over new formats and services.
  Add to the convention only what a real blueprint needed.

## Non-goals

- **Agent memory.**
  Cozi does not define how agents store, share, or curate knowledge.
  That is a separate problem,
  for another project or an existing tool.
  Until then, a blueprint can point at a Git repository of files,
  and Cozi only clones it like any other input.
- **A tool for agents.**
  Cozi is run by people and by infrastructure to set up a workspace,
  not called by an agent working inside one.
- **Scheduling and orchestration.**
  Deciding which agent runs which task, where, and when
  belongs to whatever starts the agents:
  a person, a CI pipeline, a Kubernetes controller, a software factory.
- **Sandboxing and isolation.**
  Cozi does not hide the owner's own configuration from the harness,
  and does not restrict filesystem or network access.
  Partial isolation cannot be made reliable across harnesses,
  and full isolation is a sandbox.
  Servers get a clean starting point by running only the blueprint.
- **Building the project's code.**
  Each repository owns its build toolchain and dependencies.

## What success looks like

- A team keeps several Cozi blueprints on GitHub
  and uses them to start agent sessions remotely.
- Agents deployed in Kubernetes are given tasks,
  start from an image built from a blueprint,
  run Cozi to stand up the workspace,
  and begin work from that defined starting point
  within seconds.
- Onboarding a new team member is installing Cozi
  and initializing a blueprint.
