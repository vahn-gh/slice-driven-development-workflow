# Notes for agents working in `.docs`

Read this before writing or implementing a slice.

## How the user works

- Each feature has a spec and a series of short slices. A slice describes one unit of work.
- Keep specs and slices short. Read the relevant code instead of repeating what it already shows.
- After the agent implements a slice, the user reviews the code and fixes or rewrites it as needed. Simple, readable code matters more than a complete plan.
- Keep answers short and plain.

## Writing slices

- List the units of work in order under **Slices** in `spec.md`. Use `.docs/templates/slice.md` to write and link only the first slice. Leave later slices as plain numbered items.
- Once a slice is marked `implemented`, read the code it changed before writing and linking the next slice. Repeat until the feature is done.
- Name things for what they do. Start method names with a verb that tells the reader what happens. Avoid names that only indicate direction or rely on vague words like `Info` and `Manager`.

## Implementing slices

- Implement only what the slice describes. If it has a checklist, check off each item as you finish it. Then set `status: in-review` in the frontmatter.
- Include only the technical details needed for this slice, not the whole feature. The code is the source of truth and is easier for the user to review than paragraphs of explanation.
- Run the project's linter before reporting. Run tests at this stage only if the change is critical to verify. Tests usually run when the slice moves from `in-review` to `implemented`.

## Repository rules

When copying this file into a project, replace this section with its rules for installing dependencies, running builds, handling temporary files, deleting files, and working within platform constraints.
