1. Create a branch `release/x.x.x` off `develop`.
1. Bump the plugin version.
1. Open a PR to `develop`, and CI/CD will fail if the version isn't bumped in the right places.
1. [Draft](https://github.com/studiopress/genesis-custom-blocks/releases/new) a new release tagged as x.y.z.
1. Publish that release.
1. Wait for CI/CD to deploy to [wp.org svn](https://plugins.svn.wordpress.org/genesis-custom-blocks/).
1. [Release](https://github.com/studiopress/genesis-custom-blocks-pro/wiki/Releasing) Genesis Custom Blocks Pro. It will [automatically](https://github.com/studiopress/genesis-custom-blocks-pro/pull/91) get the latest GCB free.

