---
name: slice-driven-development
description: Draft or import a feature spec in docs/features/, then plan and implement one reviewed slice at a time. Use when the developer asks for slice-driven development (SDD), supplies a ready spec, or wants to write, review, or implement a feature slice.
---

# Slice-Driven Development

Read the relevant code before proposing changes. Keep specs, slices, and replies short. Link to code instead of repeating it. Flag assumptions and open questions rather than guessing.

## Start or resume a feature

1. Use the feature the developer named. If they supplied a spec, read it and infer the feature from its title or contents. If the feature is still unclear, ask “What feature would you like to work on?” and wait before creating anything.
2. Use a short kebab-case name, such as `saved-searches`. Find or create `docs/features/<feature-name>/` from the project root, including missing parent directories. Follow `docs/AGENTS.md` and the feature's `slices/README.md` when present. Prefer templates in `docs/templates/` over the bundled ones.
3. If the feature already has a `spec.md`, read it and the current slice. Resume from the last confirmed step. If a different spec was supplied, ask how to reconcile them before moving or overwriting anything.

## Prepare the spec

- **Feature idea:** Use [the spec template](assets/spec.md) to draft `spec.md` in the feature directory.
- **Ready spec:** Move the supplied file to the feature directory as `spec.md` unless it's already there. For pasted text or a read-only attachment, save the contents there instead. Preserve the developer's wording and decisions. Fix relative links affected by the move rather than rewriting the spec from the template.

Check the spec against the code. Under **Slices**, list units of work in order as plain numbered items. Reuse an existing plan or propose one if missing. Don't create `slices/` or slice files yet.

Link to the drafted or imported spec. Ask the developer to review the goal, scope, assumptions, and slice order against their intent and the current code. **Wait for approval.** A ready spec is not approval.

## Draft one slice

After spec approval, create `slices/` inside the feature directory. Use [the slice template](assets/slice.md) to write only `slices/01-<short-name>.md` with `status: draft`. Include only the steps and decisions needed for this unit of work. Link it from the spec using a relative path. Leave later items as plain text.

Link to the slice and ask the developer to check its goal, scope, and assumptions before changing code. Wait for confirmation. Repeat the relevant review after substantial revisions to a spec or slice. Skip a review only if the developer explicitly requests it.

Before drafting each subsequent slice, confirm the previous slice is marked `implemented` and read the code it changed. Then write and link only the next numbered slice.

## Implement and review

1. Implement only the approved slice. Prefer simple, readable code. Start method names with specific verbs and avoid vague names like `Info` or `Manager`. Check off steps as you complete them.
2. Run the project's linter. Run tests now only if critical to verify the change or required by the project. Set `status: in-review`, report what you checked, and stop for code review. Leave review and testing steps unchecked until done.
3. Address feedback in the same slice. After the developer approves the code, run the relevant tests and report the results. Only mark the slice `implemented` when review and verification are complete. If blocked, explain why and keep it in review.
