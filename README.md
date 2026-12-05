# context-rag-site

The public website for Context RAG, built with Docusaurus.

Product documentation is not written here. It lives in the `context-rag` repo and is fetched at a released version named in `products.json`.

## Set up your machine, once

You need one tool: pnpm. It installs the packages, and it downloads the version of Node.js this project pins. A Node.js you already have, from Homebrew or anywhere else, is left alone and is not used.

```sh
# Install pnpm. It is a standalone program and does not need Node.js.
curl -fsSL https://get.pnpm.io/install.sh -o /tmp/pnpm-install.sh && sh /tmp/pnpm-install.sh
```

Open a new terminal, then check it:

```sh
pnpm --version
```

## Run it locally

```sh
pnpm install          # the packages, and the pinned Node.js
pnpm run content      # fetch the released product docs named in products.json
pnpm start            # preview at http://localhost:3000
```

## Preview documentation that is not released yet

```sh
pnpm run content --preview ../context-rag
pnpm start
```

A preview reads the docs from a local copy of the product repo. It does not change `products.json`, and it is never deployed.

## Check before merging

```sh
pnpm run check
```

## Rules of the road

- Use pnpm for everything. Do not run `npm` or `yarn` here; a second lock file breaks the build.
- Run Node.js through pnpm: `pnpm run <script>` or `pnpm exec <command>`. A bare `node` in your terminal is your machine's own, not this project's.
- The Node.js version is pinned in `package.json` under `devEngines`, and the pnpm version under `packageManager`. Change them there, in a commit.
