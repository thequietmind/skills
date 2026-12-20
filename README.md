# Skills

Claude Code skills from thequietmind, installable as plugins from this repository.

## The `mythal` plugin

Skills for writing task specs and queueing them up for Mythal. A spec is a short, readable statement of a piece of work that a product owner can turn into a brief, a builder can implement, and a reviewer can check. It says what the outcome is, what's in and out of scope, how to tell it's done, and how to check it without a person watching. The spec skills work without Mythal, and writing a spec doesn't start the work.

- **`/mythal:spec`** writes one spec. Describe the work after the command. It checks the request against your project, groups open questions about behavior and scope, and records your answers alongside repeatable acceptance checks. Each spec records its type of change, such as `feat` or `fix`, in frontmatter at the top, and the skill tells you which type it chose so you can correct it. It saves the result with your existing specs, following their naming, or in a new `specs/` folder. For a project's first spec it asks whether to number the filenames, as in `0001-export-tasks-csv.md`, and recommends numbering.
- **`/mythal:milestone`** writes a set of specs from a milestone or checklist. Paste the milestone after the command. It splits the work into specs, puts them in order, and writes each one with `/mythal:spec`, so each spec records its type of change. Its summary lists each spec's type beside the filename.
- **`/mythal:queue`** makes a Mythal queue file from specs, in the order they need to run, or changes the specs in one. Name the specs after the command, or use it right after `/mythal:milestone`. It checks for incomplete drafts and flags dependencies the selected queue base cannot supply.

Ask for an incomplete draft if you want to explore an idea before settling those questions. It stays in the conversation unless you ask to save it. Mythal can still execute a file labeled as a draft if you submit it.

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
