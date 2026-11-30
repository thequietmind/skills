# Skills

Claude Code skills from thequietmind, installable as plugins from this repository.

## The `spec` plugin

Two skills for writing task specs: short, readable statements of a piece of work that a product owner can turn into a brief, a builder can implement, and a reviewer can check. A spec says what the outcome is, what's in and out of scope, how to tell it's done, and how to check it without a person watching. Writing a spec doesn't start the work.

- **`/spec:spec`** writes one spec. Describe the work after the command. It reads your project first, asks about anything it can't settle, and saves the spec in your project's spec folder, or in `specs/` if there isn't one.
- **`/spec:specs`** writes a set of specs from a milestone or checklist. Paste the milestone after the command. It splits the work into specs, puts them in order, and writes each one with `/spec:spec`.

```none
/spec:spec Let people export their tasks as a CSV file from the project page

/spec:specs
## Reporting

- [ ] Show a burn rate chart on the project page
- [ ] Export the task list as CSV
```

## Install

In a terminal:

```sh
claude plugin marketplace add thequietmind/skills
claude plugin install spec@thequietmind
```

Or inside Claude Code:

```none
/plugin marketplace add thequietmind/skills
/plugin install spec@thequietmind
```

Start a new session, or run `/reload-plugins`, and the skills are ready.

## Update

```sh
claude plugin marketplace update thequietmind
claude plugin update spec@thequietmind
```

Then start a new session.

## Remove

```sh
claude plugin uninstall spec@thequietmind
```
