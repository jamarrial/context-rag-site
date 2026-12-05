---
name: pull-release
description: Bring a product's documentation into the site at a given version, a release tag or a pinned commit. Use after a product publishes a release, and to preview unreleased documentation locally before one.
argument-hint: [product id and version tag, or product id and "preview" with a local path]
---

Bring product documentation into the site: $ARGUMENTS

Follow these steps in order. Never edit a file under `content/`.

## 1. Read the rules and the manifest

Read `CLAUDE.md` and `products.json`. Find the product named in the arguments. If it is not in the manifest, say so and stop.

## 2. Decide: release or preview

- **Release.** The argument is a version, and its form depends on the product's `pin` in the manifest. Where `pin` is `tag`, it is a release tag: confirm the tag exists on the product's remote repository. Where `pin` is `commit`, it is a full commit hash, or the word `latest`, meaning the newest commit on the product's default branch: resolve it to a full hash and confirm it exists on the remote. If it does not exist, say so and stop.
- **Preview.** The argument says preview and gives a local path. A preview never changes `products.json` and is never committed. Say clearly in your report that this is a preview.

## 3. Record what is there now

List the pages currently under the product's folder in `content/`, with their titles, so you can compare afterwards. If nothing is fetched yet, note that.

## 4. Set the version

For a release only: set the product's `ref` in `products.json` to the tag or the full commit hash.

## 5. Fetch

Run the fetch command from `README.md`, in its release or preview form.

## 6. Compare

List pages added, pages removed, pages renamed, and pages whose title changed.

## 7. Find what the change breaks

For every removed or renamed page, search `sidebars.ts`, `navigation.ts` and `src/pages/` for references to it. List each reference with its file and line.

## 8. Find what is unplaced

List every fetched page that `sidebars.ts` does not place.

## 9. Check

Run `pnpm run check` and record the result. If a failure is caused by the fetched content itself, do not patch it here: report it as a defect in the product's docs.

## 10. Report

- product, version, and whether this was a release or a preview
- pages added, removed, renamed, retitled
- broken references, with file and line
- unplaced pages; name the `arrange-site` skill as the next step
- the check result
- for a release: remind the user to run the `site-reviewer` before merging

## Done when

- For a release, `products.json` names the tag or the full commit hash, and the fetched content is that version
- For a preview, `products.json` is unchanged
- Every added, removed and renamed page is listed
- No file under `content/` was edited
