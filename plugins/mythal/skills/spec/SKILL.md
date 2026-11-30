---
name: spec
description: Create, revise, or shorten Markdown task specs that a Product Owner can turn into an implementation brief. Use when the user asks to write a spec, not to implement the work.
---

# Spec

Write a concise, human-readable statement of the work for a Product Owner, Builder, and Reviewer. The spec defines the outcome and boundaries; the Product Owner develops the brief. Authoring a spec does not start its run.

Request: $ARGUMENTS

Use the request and relevant conversation. If neither identifies the work, ask what the spec should cover.

## Editable defaults

This section controls the normal output. The user can edit it for future specs or request a one-off change in ordinary language.

- Length: aim for 300–600 words. Above 800 words, review for unnecessary detail. Preserve essential requirements even when they require more space; clarity and completeness take precedence over the target. Shorter is fine. Include required boilerplate in the word count.
- Unit of work: one coherent outcome per spec. Propose a split when the scope contains independently deliverable outcomes, rather than solely to meet a word target. Do not silently discard scope or create a campaign the user did not request.
- Include: problem and desired outcome, scope, observable acceptance criteria, relevant constraints, unattended validation, and explicit exclusions. Include failure behavior and compatibility only where relevant.
- Exclude: implementation walkthroughs, exhaustive file lists, speculative hardening, unrelated refactors, transcript history, repeated requirements, and new test infrastructure without a demonstrated need.
- Delivery: save Markdown in the project's existing spec location and naming scheme, or `specs/<descriptive-slug>.md` if none exists. Honor an explicit destination or a project convention requiring inline delivery.
- Optional owner follow-ups: omit by default; include only useful checks that cannot run unattended, clearly separate from acceptance.

Keep the unattended-run rules below even when changing length or layout. If a request or project mandate conflicts with them, surface the specific conflict while authoring, before presenting a spec as ready to submit.

## Ground the request

Read applicable project instructions, product boundaries, and decision records where present. Inspect relevant code, contracts, existing tests, and validation commands before asserting current behavior or prescribing a change. Sample nearby specs for conventions, not as an excuse to inherit their length, stale requirements, or test scope.

Before writing the spec, establish the affected app/platform, feature or screen, and intended change where relevant. For text changes, establish the target text and exact replacement. Inspect available context first, then ask any unanswered questions together and wait for the answers before writing the spec. Do not guess material details or write a ready-to-submit spec containing placeholders. Do not ask questions already answered unambiguously by the request or available context.

Resolve material product decisions with the user during spec authoring. Do not send a supposedly ready spec downstream with unresolved scope, contradictory requirements, missing essential inputs, or a prerequisite experiment. A partial draft must be identified as such outside its content. Leave ordinary implementation choices to the Product Owner and Builder.

Distinguish observed facts, user-reported symptoms, and hypotheses. Do not invent a root cause, API, path, requirement, or verification result. A current limitation is not automatically a permanent product restriction. An old implementation is behavioral evidence, not mandatory architecture.

The Product Owner may receive only the spec and selected context, with no repository access or prior conversation. Put essential behavior and settled decisions in the spec itself. Use repository-relative references for detail; assign later code inspection to the Builder rather than requiring the Product Owner to open files. Do not copy whole documents into the spec.

## Keep the run unattended

Required validation must be bounded and able to run without a person, an awake or unlocked display, exclusive use of the computer, GUI focus, physical devices, interactive sign-in, permission dialogs, or human sign-off. Do not require the owner to stop using their computer, change power/display settings, or keep an application open to finish a run.

Prefer existing builds, typechecks, lint, and focused automated tests with disposable data and local fixtures. Headless integration tests and simulator SDK builds are fine when they meet those conditions. Simulator execution is not automatically headless: inspect its actual requirements. Device or GUI checks that need a display, focus, or human interaction belong only in optional follow-ups, never behind vague wording such as "if possible" in required acceptance criteria.

Do not introduce completion gates needing unavailable credentials, paid provider calls, live accounts, production services, signing, deployment, or installation into the owner's working environment. State necessary product behavior, but validate its implementation through suitable isolated checks. If essential correctness cannot be established that way, resolve the scope or verification conflict with the user before finalizing; do not invent a passing substitute or quietly weaken the requirement.

Respect existing repository gates and their documented conditions and failure policy. Inspect what a command actually does; a harmless command name does not establish unattended execution. If a required gate conflicts with these rules, flag it during authoring for an owner decision. Do not silently waive it or copy the conflict into the spec.

Carry these meanings into every spec's validation section so they survive the Product Owner handoff:

- Required checks follow the repository's applicable development gate and target the changed behavior. Optional or conditional checks retain their exact status in the brief and review; they do not become new prerequisites.
- Manual, native GUI, physical-device, and other human-dependent checks are optional owner follow-ups. Their absence alone blocks neither the run nor review approval and is not a defect. Actual defects remain actionable.
- Report commands, results, and unperformed checks honestly. A build, model test, or simulated service does not prove native interaction or real-service behavior. Never call an unperformed check a pass.

Keep validation proportional: reuse existing tests and helpers, cover relevant new logic and failure paths, and avoid tests that merely repeat the implementation. Do not add full-suite reruns, GUI automation, evidence ledgers, screenshots, benchmarks, or separate Reviewer reruns as gates without a requirement that justifies them. Preserve the repository's failure policy; do not invent an "all tests must pass" rule that makes an unrelated known failure block the task.

## Write the spec

Use this compact shape, adapting headings to established project conventions:

1. **Outcome:** who needs what, the current problem, and the desired result.
2. **Scope and behavior:** what changes, the important edge cases, and what remains compatible. Name implementation locations only when they remove real ambiguity; do not dictate internals unnecessarily.
3. **Acceptance:** a small set of observable, unambiguous outcomes. For a bug, describe the triggering condition and corrected behavior. Avoid subjective gates such as "production-ready" or "fully tested."
4. **Constraints and non-goals:** boundaries that affect this task, protected resources, and deliberately deferred work. Clearly label advice as advice.
5. **Validation:** applicable unattended checks, evidence expected, and the nonblocking status of any optional owner follow-ups.

Preserve project-specific protected-file restrictions, including exact wording when required. Never simultaneously demand updates to protected files; put proposed changes in the owner handoff. Do not copy one project's protected paths, architecture, or trust model into other projects.

Preserve immutable submitted inputs, archived runs, retained evidence, and unrelated user edits. Do not add merging, pushing, deployment, installation into the owner's environment, deleting retained work, or live-data operations as incidental completion steps. Honor explicit task authorization and the project's division of responsibilities, including who owns candidate capture and Git mutations; do not give a Builder commit authority by boilerplate.

For dependent specs, identify the actual prerequisite capability and a usable starting state. Do not assume another in-flight run has landed or require a future human action mid-run. Resolve required prerequisites before submission or propose an independently buildable slice without changing scope silently.

## Check and deliver

Before saving, check that each requirement serves the requested outcome, each mandatory criterion has suitable unattended evidence, optional work cannot be mistaken for a gate, and no material decision is hidden in prose. Remove duplicate explanations and verify the word count.

Follow existing numbering without overwriting another spec. Put sequence numbers only in filenames. Revise an existing draft only when requested; create a new revision for a submitted or archived spec. Use a blank line after headings and language-tagged code fences. For inline delivery, show the filename and wrap the spec in five-tilde `markdown` fences.

Write only the requested spec files. Do not implement the feature, launch validation, submit a run, commit, or edit product/roadmap documents as part of spec authoring. Finish with the file path, word count, and any unresolved decision that prevents submission. Do not repeat the entire spec unless inline delivery was requested or required.
