# Upgrade deferrals

Active version pins and the upstream conditions that need to change before they can be lifted.
Delete entries from this file the moment they're resolved.

## Node.js: major 24

- **Pin:** `renovate.json` allows `node` (`mise.toml` and `engines.node`) only below 25.
- **Why:** Vercel rejects any Node.js major it doesn't build (`BUILD_UTILS_NODE_VERSION_INVALID`);
  it lists 22.x and 24.x in its
  [supported versions](https://vercel.com/docs/functions/runtimes/node-js/node-js-versions).
- **Revisit when:** Vercel lists Node.js 26.x. Then remove the rule, and Renovate reopens the major
  update.

## tar: major 8

- **Pin:** `package.json` `resolutions` send `tar@npm:^7.5.22` and `tar@npm:^7.5.7` to `^8.0.4`.
- **Why:** every tar 7 release from 7.5.22 is affected by
  [GHSA-25mm-r35j-6hgm](https://github.com/advisories/GHSA-25mm-r35j-6hgm), fixed in 8.0.0. The tar
  7 dependents (`@sanity/cli`, `@sanity/workbench-cli`, `node-gyp`, `skills`) are still on tar 7 in
  their latest releases.
- **Breaks:** tar 8 replaced its API. Sanity CLI's `backups download`, `init --template`, `deploy`
  and `media import`, and `workbench deploy`, call the tar 7 API and fail on tar 8.
- **Revisit when:** `@sanity/cli` and `@sanity/workbench-cli` depend on tar 8 or call its API. Then
  remove both resolutions.
