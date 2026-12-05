---
name: arrange-site
description: Place pages in the site's order by editing the sidebars and the navigation. Use after pull-release reports unplaced pages, when a site page is added, and when the structure note changes.
argument-hint: [the pages to place, or leave empty to place everything unplaced]
---

Place these pages in the site's order: $ARGUMENTS

Follow these steps in order. Edit only `sidebars.ts` and `navigation.ts`.

## 1. Read the structure

Read `CLAUDE.md`, then `structure.md` in the notes folder. That note is the authority on order. If the notes folder is not reachable, say so and stop.

## 2. List the pages and where they are now

- every fetched page under `content/`, with the `title`, `audience` and `workflow` values from its front matter
- every page under `src/pages/`
- every entry in `sidebars.ts` and `navigation.ts`

From these, list the unplaced pages and the entries that point at nothing.

## 3. Place each unplaced page

For each one, find the rule in `structure.md` that covers it, and place it where that rule says. Within a section, use the order the note gives. If the note orders a section by the workflow registry, read the order from the Workflows page in the fetched docs.

## 4. Do not guess

If no rule covers a page, or two rules do, do not place it. Write a proposed addition to `structure.md`, in the note's own form, and put it in your report for the user to accept.

## 5. Remove dead entries

Remove every entry that points at a page that no longer exists.

## 6. Leave the rest alone

Do not move a page that is already placed, unless `structure.md` changed since it was placed. If it did, apply the change and list every move.

## 7. Check

Run `pnpm run check`. Fix failures your edits caused.

## 8. Report

- pages placed, each with its section and the rule that put it there
- dead entries removed
- pages moved, and why
- pages left unplaced, each with the proposed change to `structure.md`

## Done when

- Every page is placed, or is listed as unplaced with a proposal
- No entry points at a missing page
- Every placement names the rule it follows
- Only `sidebars.ts` and `navigation.ts` were edited
