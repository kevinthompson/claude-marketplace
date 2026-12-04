# Working in this repository

This repository is the `kevinthompson` Claude Code plugin marketplace. `.claude-plugin/marketplace.json` lists its plugins, and each lives in its own folder under `plugins/`.

## The issues plugin

`plugins/issues/` is the `issues` plugin: its manifest in `.claude-plugin/plugin.json`, its `issues:*` skills in `skills/` and its hooks in `hooks/`. `plugins/issues/bin/issues` is the `issues` CLI from [kevinthompson/issues-cli](https://github.com/kevinthompson/issues-cli) bundled into one file, which the plugin puts on the PATH of Claude sessions. It is generated; never edit it by hand.

- **Rebuild the bundle** with `npm run build:issues-cli`, which bundles the release `package.json` pins, and commit its output. `npm run check:issues-cli` fails when the committed bundle differs from a fresh build.
- **Update the pinned CLI** by changing the tag in `issues-cli`'s entry in `package.json` (`github:kevinthompson/issues-cli#vX.Y.Z`), running `npm install` to update `package-lock.json`, then rebuilding the bundle. Commit all three together, with the same tag in the `npm install -g` advice of the `work` and `create` skills.
- **Bump the plugin's version** in `plugins/issues/.claude-plugin/plugin.json` with any change installed sessions should get, including a new CLI bundle: major for changes that break how people use it, minor for new behavior, patch for fixes. Installed plugins update only when the version changes.

## Checks before committing

`npm install` installs `scripts/pre-commit` as the git hook through simple-git-hooks. It runs `npm run check:issues-cli` and refuses a commit whose bundle differs from a fresh build.

## Trying a change

Load the plugin from the checkout with `claude --plugin-dir plugins/issues`, and validate it with `claude plugin validate plugins/issues`. Installed copies pick up a pushed change after `claude plugin marketplace update kevinthompson` and `claude plugin update issues@kevinthompson`.

## Conventions

Commits follow Conventional Commits, scoped to the plugin they change, such as `issues`.
