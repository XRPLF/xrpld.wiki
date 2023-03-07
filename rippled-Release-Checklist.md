This page is a work in progress and you should feel free to update it!

## Pre-release

- [ ] Your changes should be on a branch.
- [ ] Your changes should have unit tests.
- [ ] Build your code.
- [ ] Run the unit tests.
- [ ] Get a full code review.
- [ ] Wait for a releaser to include your PR in a beta release.

## Release

- [ ] In the release notes, ensure there is a dedicated section outlining the names of new amendments that are introduced.
- [ ] Bump the version number with a commit that has the message: "Set version to <VERSION>" ([example](https://github.com/XRPLF/rippled/commit/ba3c0e51455a88d76d90b996f20c0f102ac3f5a0)). Include the release notes (`RELEASENOTES.md`) in this commit.
- [ ] Commit and push to github (develop, release, master if a stable release).
- [ ] Create a [release on github](https://github.com/ripple/rippled/releases) with an appropriate tag name (the version number).
- [ ] Post the release notes on the XRPL Dev Blog.
- [ ] Open a PR to update [the docs](https://github.com/ripple/xrpl-dev-portal) if appropriate.
- [ ] Send an announcement message to [ripple-server](https://groups.google.com/forum/#!forum/ripple-server).
- [ ] Update altnet servers. Internal to Ripple: open a ticket in `IN`/`INS` (Infrastructure). Update other servers depending on the type of release (e.g. stable releases should be deployed to Mainnet servers).