# Skills

Claude Code skills from thequietmind, installable as plugins from this repository.

## The `mythal` plugin

Skills for writing task specs and queueing them up for Mythal. A spec is a short, readable statement of a piece of work that a product owner can turn into a brief, a builder can implement, and a reviewer can check. It says what the outcome is, what's in and out of scope, how to tell it's done, and how to check it without a person watching. The spec skills work without Mythal, and writing a spec doesn't start the work.

- **`/mythal:spec`** writes one spec. Describe the work after the command. It reads your project first, asks about anything it can't settle, and saves the spec where your project keeps its specs, or in a new `specs/` folder if it doesn't have any yet.
- **`/mythal:milestone`** writes a set of specs from a milestone or checklist. Paste the milestone after the command. It splits the work into specs, puts them in order, and writes each one with `/mythal:spec`.
- **`/mythal:queue`** makes a Mythal queue file from specs, in the order they need to run, or changes the specs in one. Name the specs after the command, or use it right after `/mythal:milestone`.

```none
/mythal:spec Let people export their tasks as a CSV file from the project page

/mythal:milestone
## Reporting

- [ ] Show a burn rate chart on the project page
- [ ] Export the task list as CSV

/mythal:queue the reporting specs
```

## Install

In a terminal:

```sh
claude plugin marketplace add thequietmind/skills
claude plugin install mythal@thequietmind
```

Or inside Claude Code:

```none
/plugin marketplace add thequietmind/skills
/plugin install mythal@thequietmind
```

Start a new session, or run `/reload-plugins`, and the skills are ready.

## Update

```sh
claude plugin marketplace update thequietmind
claude plugin update mythal@thequietmind
```

Then start a new session.

## Remove

```sh
claude plugin uninstall mythal@thequietmind
```
