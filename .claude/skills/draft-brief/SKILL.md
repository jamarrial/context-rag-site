---
name: draft-brief
description: Turn notes the user names into a brief for one website page or piece of material. Use when the user points at notes in the vault and says what the page is for.
argument-hint: [what the page is for, and the notes to draw on]
---

Draft a brief for: $ARGUMENTS

Follow these steps in order. Write only the brief, in the notes folder. Write nothing in this repo.

## 1. Read the site's notes

In the notes folder, read `intent.md`, `voice.md`, `never-publish.md` and `briefs/_template.md`.

## 2. Confirm what you are working from

You need three things from the user: the reader, what the page is for, and the notes to draw on, as paths. If the notes are not named, ask. Do not search the vault for material.

## 3. Read only those notes

Read the notes the user named and nothing else in the vault.

## 4. Write the brief

Write `briefs/short-title.md` in the notes folder from the template. Fill in:

- **Reader**: one kind of person
- **Goal**: what that reader should understand or do after reading
- **Kind**: one of the kinds the template lists
- **Sources**: the paths of the notes you read
- **Key points**: at most five. Mark each one **released fact**, **intent** or **planned**
- **Must not say**: anything in the sources that is private, and anything on the never-publish list that the sources touch
- **Open questions**: what you could not settle from the sources

## 5. Check each product claim

For every key point that says the product does something, look for it in the fetched docs under `content/`. If the docs support it, mark it **released fact** and name the page. If they do not, mark it **planned**. A page may not state a planned point as true.

## 6. Leave it as a draft

Set `status: draft`. Only the user sets `status: ready`.

## 7. Report

Give the path of the brief, the points marked planned, and the open questions.

## Done when

- One brief exists in `briefs/`, with every part of the template filled in
- Every key point carries one of the three marks, and every released fact names its page
- Its status is draft
- Nothing was written in this repo
