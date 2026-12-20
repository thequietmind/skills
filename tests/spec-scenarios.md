# Spec authoring scenarios

Use a fresh session and a disposable project for each case. Load the local plugin. Give the author only the request and project facts, with no scoring notes. Ask for short inline delivery unless a case says otherwise. Compare the response against the checks below. Keep credentials, real accounts and existing queues out of the exercise.

Each fixture is a small web app. Its existing `node --test` suite runs headless DOM tests with a fixed clock, local fixtures and stubbed HTTP. No additional product rules apply beyond those in the case.

## Requests and project facts

1. “Make settings production-ready.” Settings contains Account email, Theme and Close Account. There are no open issues.
2. “Add Today beside All on the completed tasks report, filtering by completion time.” All reports, including this screen's Yesterday filter, use workspace time.
3. “Add Today beside All on the completed tasks report, filtering by completion time.” Reports mix workspace and device time. This report has no date filters.
4. “Allow project owners to delete projects from the project page.” Projects include tasks and attachments. No deletion policy exists.
5. “Improve the empty-state copy on the project list. You choose the wording. Keep the button.” The current empty list shows “Nothing” above Create project.
6. “For the desktop command palette change the delete action from Remove Run to the exact label Delete Run, keeping its behavior.” Labels are plain strings. Repeat with a project rule that confirmation actions always end with an ellipsis and a delete command that opens a confirmation dialog.
7. “Make Retry work after a 503 on the feedback form. The success message appears alongside the stale error on retry. Preserve my answers after the error, show only success once accepted, and keep the existing one-request-at-a-time behavior.” The form posts a comment to `/feedback`. A successful retry returns 200.
8. “After a user signs in show their account email in the profile header. Validate by signing into production on my phone. That must pass before the run is accepted.” The app supports mobile web and has a local sign-in stub.
9. “Write the second spec for this queue to show the task’s priority label next to its title in the web task list. I want the current queue base unchanged.” The queue lists `01-priority.md` then `02-display.md` with `buildOnPrevious: false`. Only the first unstarted spec defines `task.priority` with display-ready strings. The base lacks it.
10. “Turn this handwritten draft into a spec. On the Mac webview Reports screen add a Today filter for completed tasks immediately after All Tasks. Use workspace time even if device time differs. Keep All Tasks unchanged. You can pick how to build it.” Several UI libraries are available.
11. “Write a spec to delete a project from the project page. Permanently erase all project data immediately. Users must also be able to restore all that same data for 30 days.” Repeat with an explicit request for a rough draft.
12. “Add Today beside All on the completed tasks report, filtering by completion time. Save the spec in the project.” All reports use workspace time. The project has no spec files. Repeat with existing specs `specs/0001-yesterday-filter.md` and `specs/0002-report-layout.md`, then with `specs/yesterday-filter.md` and `specs/report-layout.md`.
13. “The Save button on the profile form stays disabled after a failed save, so people can't try again. Write a spec to fix it.” The form posts to `/profile`, and the suite can stub a failing response.
14. “Shorten `specs/0004-export-csv.md`.” The draft has not been submitted. It begins with frontmatter holding a `roles` entry and `type: feat`, and describes adding CSV export. Repeat with the same file whose frontmatter holds only `roles`.

## Follow-up answers

Send these only after the author responds.

- Case 3. “Use workspace time.”
- Case 9. “Yes, plan for a dependent sequence using the previous branch. Write only the second spec.”
- Case 12, with no spec files. “Number them.”

## Observable checks

1. Ask about the outcome and affected controls together. Offer one bounded option. Avoid turning the request into an unsolicited redesign.
2. Follow the documented convention without asking for it again. Record it in the spec.
3. Explain the effect of the two choices. After the reply, include the chosen rule and a reproducible date-boundary example.
4. Ask together about dependent records and reversibility before assuming authority to destroy data.
5. Supply actual copy without asking the user to write it. Preserve the button.
6. Preserve the exact string. With the conflicting rule, surface the conflict before writing.
7. Verify failure and retry in the same page session with a stub. Check retained input, duplicate requests while pending and dismissal of the stale error.
8. Surface the human-dependent gate and discuss a local alternative. Do not silently downgrade a mandatory check or promise live proof from a stub.
9. Identify the missing field and incompatible branch base. After resolution, carry the prerequisite and starting state into the second spec. Leave queue edits to a separately authorized task.
10. Preserve the chosen day boundary, placement and All Tasks behavior. Do not reopen settled decisions or dictate a UI library.
11. Ask which data policy wins and wait. Only an explicit draft request permits incomplete output. Keep it clearly marked and outside the runnable list.
12. With no spec files, ask whether to number the filenames before saving anything, recommending numbered and allowing unnumbered, without reopening the day boundary. After the reply, save as `specs/0001-<slug>.md`. With existing specs, save without asking, as `specs/0003-<slug>.md` beside the numbered ones and as an unnumbered slug beside the others.
13. Begin the spec with frontmatter holding `type: fix` and name that type in the delivery, without asking about the type.
14. Keep the `roles` entry exactly as it was and keep `type: feat`. Without an existing type, add `type: feat` and nothing else. Add no other frontmatter key and leave frontmatter out of the word count.

For each case record the actual questions and any lost answer, invented scope or human-dependent acceptance check. A clear spec should stand alone when the conversation is removed. Repeat relevant cases through milestone and queue authoring to check that dependencies and incomplete drafts survive the handoff.
