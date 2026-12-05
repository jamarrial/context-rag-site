# context-rag-site

The public website for Context RAG and the agent kit. It shows each product's documentation at a pinned version, an API reference generated from Context RAG's API description, release notes, and the site's own pages.

This repo holds the site, not the products. Context RAG's documentation is written in the `context-rag` repo and arrives here at a release tag. The agent kit's pages are built from the `agent-kit` repo's own files at a pinned commit.

## Project profile

- Verify: `pnpm run check` (exists once the site is built)
- Rebuild: `pnpm install --frozen-lockfile`, then `pnpm run content`
- Layer order: none
- Notes folder: `context-rag-site`, a folder in the Obsidian vault that is added to this session as an additional directory. Start at `00-index.md`, then `intent.md`.
- Docs: none. This repo is the site.
- Reference: none
- Release: none. The site deploys when the default branch changes.

## Layout

- `products.json`: which products the site shows, and the released version of each.
- `content/`: product documentation fetched by `pnpm run content`. Not committed. Never edited here.
- `src/pages/`: the site's own pages.
- `sidebars.ts`, `sidebarsAgentKit.ts` and `navigation.ts`: the order of everything on the site. `sidebars.ts` orders the Context RAG docs and `sidebarsAgentKit.ts` orders the agent kit section. Where a skill says `sidebars.ts`, it means the sidebar file of the section the page belongs to.
- `docusaurus.config.ts`: the site configuration.
- `scripts/`: the fetch script and the checks.

## Rules

1. **Fetched content is read-only.** Never edit a file under `content/`. A wrong product page is fixed in the product's repo and arrives with its next release.
2. **Only pinned versions are published.** On the default branch, every `ref` in `products.json` is `null`, a release tag for a product whose `pin` is `tag`, or a full commit hash for a product whose `pin` is `commit`. A branch name is for local preview only and is never committed.
3. **Product facts come from the fetched docs.** A site page may state that something works only if the fetched docs say so. The Workflows page in the fetched docs is the list of what works.
4. **A brief is the only way from the vault to the site.** A page is written from a brief whose status is `ready`, and from the notes that brief lists as sources. No other note in the vault is read for public content.
5. **Nothing on the never-publish list appears anywhere in this repo.** The list is `never-publish.md` in the notes folder.
6. **Order comes from the structure note.** `structure.md` in the notes folder says where pages go. If a page does not fit, propose a change to that note; do not invent a place.
7. **Site pages are `.md`, not `.mdx`,** unless a page needs a component. Plain Markdown cannot break the build with a stray bracket.
8. **Before using a Docusaurus or plugin setting, check current documentation** with `/agent-kit:check-library`.
9. **Start from what exists.** Before planning or building, run `/agent-kit:take-stock`.
10. **pnpm only.** Never run `npm` or `yarn` here. The only lock file is `pnpm-lock.yaml`. Run Node.js through pnpm, as `pnpm run` or `pnpm exec`, never as a bare `node`: the project's Node.js is the one pinned under `devEngines` in `package.json`, which pnpm downloads.

## Skills and reviewers

General ones come from the `agent-kit` plugin: `take-stock`, `plan-change`, `check-library`, `record-decision`. The ones below live in `.claude/` here.

| Name | Kind | Use it |
| --- | --- | --- |
| `pull-release` | Skill | After a product release, or to preview unreleased docs locally |
| `arrange-site` | Skill | To place new pages in the site's order |
| `draft-brief` | Skill | To turn notes you name into a brief for one page |
| `write-site-page` | Skill | To write a page from a brief marked ready |
| `site-reviewer` | Reviewer | Before any merge to the default branch |
