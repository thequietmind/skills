---
name: milestone
description: Turn a pasted roadmap milestone, checklist, or explicit multi-part request into an ordered set of concise task specs, using the mythal:spec skill for each file. Use when the user asks for multiple coordinated specs; use mythal:spec for a single task.
---

# Milestone

Create a coordinated set of specifications from the user's milestone or checklist. Use the installed `mythal:spec` skill as the authority for writing each individual spec, including its clarification, length, scope, and unattended-validation rules. This skill handles decomposition, shared decisions, ordering, and coverage across the set.

Milestone or request: $ARGUMENTS

## Accept the input

Accept a heading and Markdown checkboxes pasted directly after `/mythal:milestone`, including multiline input. No file path, quoting, code fence, or special format is required. Also accept a clearly identified milestone from a repository file or the relevant conversation. If the user invokes `/mythal:milestone` without identifying the work, ask them to paste the milestone or checklist and wait for it.

Treat the supplied items as the requested scope. Preserve their meaning and conditions. HTML comments such as `<!-- 8 -->` are source annotations; do not turn unexplained numbers into budgets, deadlines, priorities, dependencies, or spec counts. Checked items indicate reported completion, not independent proof; use them as context unless the user asks to include them in the new work.

## Establish the shared scope

Read applicable repository instructions, product boundaries, relevant contracts, and current implementation. Resolve material questions that affect the set before writing any specs: affected apps/platforms, intended behavior, authorization boundaries, compatibility, and essential prerequisites. Ask unanswered questions together, wait for the answers, and reuse settled answers throughout the set. When the specs will be saved to a project that has no spec files yet, include the first-spec filename question from `mythal:spec`'s Delivery default here, once for the set, and pass the answer with each intended filename. Numbered filenames follow the planned order. Do not ask for another approval merely to start writing when the request already authorizes it and the scope is clear.

Use Claude Code's Skill tool to invoke `mythal:spec` for each planned task. The `mythal:spec` skill must be installed and available for Claude to invoke; its default invocation settings permit this. If it is unavailable or invocation is denied, explain the missing dependency and stop before generating substitute specs. Do not alter permissions or maintain a copied version of its writing rules here. Skill invocation supplies instructions to Claude; it does not by itself create a separate worker or a programmatic loop. Keep responsibility for completing this whole set in the current conversation.

## Divide and order the work

Choose a small set of coherent, independently reviewable outcomes. Merge related checklist items or split a large item where the behavior and dependencies justify it. Do not assume one checkbox means one spec, and do not split solely to meet a word target. Preserve every requested requirement without adding adjacent features.

Before writing, establish each spec's outcome, covered checklist items, exclusions, prerequisite capabilities, and expected starting state. Order the specs so those capabilities exist before dependent work runs. Keep the plan concise; use descriptive names until actual filenames are assigned under the project's conventions.

Include the minimum correctness, authorization, failure handling, and restart safety needed when a capability first becomes usable. A later hardening or recovery task must not be the only thing that makes an earlier result safe. Cross-spec decisions must remain consistent; do not leave incompatible assumptions for separate Product Owners to resolve independently.

Distinguish authoring order from execution readiness. A later spec may depend on the reviewed and integrated result of an earlier spec in this set, but must say so explicitly. Do not claim the prerequisite is already implemented or that an existing worktree will acquire it automatically. Describe the required capability and starting state without inventing API names, commit hashes, or implementation details that have not been established.

## Write each spec through spec

Invoke `mythal:spec` sequentially for each planned outcome, passing its bounded request, settled shared decisions, covered requirements, exclusions, prerequisite capabilities, and intended filename or delivery format. Include the instruction that this is one item in the user-requested set and that authoring should continue with the remaining items afterward. Supply enough context for that spec to stand on its own; a Product Owner may receive only that file.

Follow the individual skill's rules rather than weakening them to finish the batch. If it discovers a material unanswered question, pause affected authoring, ask the user, and reconcile any already-written drafts that the answer changes. Do not propagate guesses or placeholders into later specs. Reuse repository facts already inspected, while checking the specific code and validation relevant to each item.

Obtain each spec's change type through `mythal:spec`, like the rest of the spec, passing any type the user has settled. After each invocation, inspect the actual resulting spec or inline output, including its `type` frontmatter, before moving on. Preserve user edits and submitted or archived inputs. Keep all paragraphs and list items on single source lines without hard wrapping.

## Check the set and deliver

Check that every requested checklist item is covered, no unrelated requirement was introduced, dependencies are explicit and acyclic, each spec has a usable starting state, and shared behavior is consistent. Apply the spec skill's unattended-validation and evidence rules to each file; shared boilerplate or an index does not replace essential constraints inside a spec.

Return a compact index in the response with each filename and its type, outcome, prerequisites, and the checklist items it covers. Identify unresolved decisions and prerequisites. Keep incomplete drafts separate from runnable specs. For dependencies on earlier changes, identify the starting branch requirement so the queue can honor it. Create an index file only when requested or required by an established project convention.

Author only the requested specs. Do not implement their features, execute tests, submit runs, start a queue, integrate results, or mark roadmap checkboxes complete. Creating a spec set grants no execution or integration authority. Stop when the complete requested set and its coverage summary are delivered.
