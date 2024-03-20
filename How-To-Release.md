# How To Release

1. Create a branch `release/x.x.x` off `develop`
1. Bump the version
1. Open a PR to `develop`, CI/CD will tell you if the version is bumped in the right places
1. [Draft](https://github.com/studiopress/genesis-custom-blocks/releases/new) a new release
1. Publish that release
1. Wait for CI/CD to deploy to [wp.org svn](https://plugins.svn.wordpress.org/genesis-custom-blocks/)

