---
name: write-site-page
description: Write one website page from a brief that is marked ready. Use when a brief's status is ready, and to revise a page after its brief changes.
argument-hint: [the brief's file name]
---

Write the page for this brief: $ARGUMENTS

Follow these steps in order.

## 1. Read the brief and the site's notes

In the notes folder, read the brief, then `voice.md` and `never-publish.md`. Read `CLAUDE.md` in this repo.

If the brief's status is not `ready`, say so and stop.

## 2. Read the sources, and only the sources

Read the notes the brief lists under Sources. Read no other note in the vault.

## 3. Read the product facts

For each key point marked **released fact**, read the page in `content/` that the brief names, and confirm it still says so. If `content/` is empty, run the fetch command from `README.md` first. If a fact is no longer supported, stop and tell the user: the brief needs revising.

## 4. Write the page

Put it under `src/pages/`, as a `.md` file, with a `title` and a `description` in its front matter.

- The first paragraph says what the reader gets from this page.
- Each key point becomes one short section.
- A released fact links to the docs page that supports it.
- An **intent** point is written as the project's aim, never as a feature.
- A **planned** point appears only under a heading that says Planned, and only if the brief asks for it.
- Nothing under Must not say appears, in any wording.
- Follow `voice.md`.
- End with what the reader should do next, as a link.

## 5. Record it in the brief

In the brief's front matter, set `page` to the page's path and `status` to `written`.

## 6. Get it reviewed

Delegate to the `site-reviewer` subagent with the path of the page and the path of the brief. Show its findings unchanged. Fix every finding marked Blocks.

## 7. Check

Run `pnpm run check`.

## 8. Report

Give the path of the page and the reviewer's verdict. Name the `arrange-site` skill as the next step.

## Done when

- One page exists under `src/pages/`, written from one ready brief
- Every product claim on it links to a fetched docs page that supports it
- The brief records the page
- The reviewer's findings were shown, and none marked Blocks remains
