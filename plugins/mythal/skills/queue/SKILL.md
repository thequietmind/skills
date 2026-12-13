---
name: queue
description: Make or change a Mythal queue file, which lists specs for Mythal to run one after the other. Use when the user asks to queue up specs, make a queue, or change the specs in a queue.
---

# Queue

Write a Mythal queue file: an ordered list of specs that Mythal runs one after the other, each in its own worktree and branch. Writing a queue file doesn't start it.

Request: $ARGUMENTS

Use the request and relevant conversation, such as specs just written with `mythal:milestone`. If neither says which specs belong in the queue, ask, and wait for the answer.

## The file

A queue file is YAML in a `queues/` directory in the project root, and holds exactly two things: `buildOnPrevious` and the list of specs.

```yaml
# queues/0001-stand-up-react-app.yaml

buildOnPrevious: true

specs:
  - specs/0160-create-vite-project.md
  - specs/0161-add-routing.md
  - specs/0162-add-sign-in-screens.md
```

- **`specs`** lists each spec's path from the project root, in the order they run. Every spec has to exist when the queue starts, so list only files that are there. Find the specs directory in the project's `mythal.yaml` under `specs.directory`, then in `~/.config/mythal/mythal.yaml`; it is `specs` if neither sets it.
- **`buildOnPrevious: true`** starts each run from the previous run's branch, so later specs build on earlier ones. Use it when a spec needs the work of a spec before it. **`false`** starts every run from the same place, for specs that don't depend on each other. Leave it out only when the user wants the `queues.buildOnPrevious` setting in `mythal.yaml` to decide.
- Add nothing else. Mythal refuses a queue file with any other key.

## Order the specs

Put each spec after the specs it depends on. Read the specs to find their prerequisites, and keep the user's order where nothing forces another. If two specs depend on each other, or a prerequisite isn't in the list or the project, say so and ask before writing the file.

Check every listed spec for explicit draft status or unresolved blockers. If a spec is incomplete, ask how to resolve it before writing the queue. When a prerequisite exists only on a preceding run’s branch, verify that the effective `buildOnPrevious` is true. If the requested base is incompatible or unknown, explain the dependency and ask before changing it. Apply these checks to edits too.

## Name a new queue

Name the file for the queue's name, in lowercase words joined by hyphens, with a `.yaml` extension. The queue's runs are named for it, so keep it short. If the project's queue files start with numbers, such as `0001-`, give the new one the next number at the same width. Use the name the user gives; otherwise name it for what the queue delivers, and say the name you chose.

## Change a queue

To change an existing queue, edit its file: add specs, remove them, reorder them, or set `buildOnPrevious`. Keep the rest of the file as it is. Changing a queue file doesn't change a queue that has already started.

## Finish

Write only the queue file. Don't edit the specs, and don't start the queue. Finish with the file's path, its specs in order, and whether each builds on the one before, then give the command that starts it:

```sh
mythal run queues/0001-stand-up-react-app.yaml
```
