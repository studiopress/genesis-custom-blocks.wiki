## Release the WP.org plugin version (updates from WP.org, deployed using SVN)
1. Create a branch `release/x.x.x` off `develop`.
1. Bump the plugin version.
1. Open a PR to `develop`, and CI/CD will fail if the version isn't bumped in the right places.
1. [Draft](https://github.com/studiopress/genesis-custom-blocks/releases/new) a new release tagged as x.y.z.
1. Publish that release.
1. Wait for CI/CD to deploy to [wp.org svn](https://plugins.svn.wordpress.org/genesis-custom-blocks/).
1. You will need to log in at https://wordpress.org/plugins/genesis-custom-blocks (talk to your team for access if needed), click the "This plugin has a pending release that requires confirmation" banner on the plugin page, and approve the release.


## Release the WPE plugin version (updates from WPE servers)
1. Download the WPE zip created under Circle 'zip' artifacts for the tagged release commit.
1. Use the Internal Plugin Release pipeline in #wpe-wordpress-plugins in WPE Slack. You will need to generate a new `info.json` file based on the [existing `info.json`](https://wpe-plugin-updates.wpengine.com/genesis-custom-blocks/info.json), updating the fields:
    - version
    - last_updated
    - tested
    - versions (add new version number)

## Release Genesis Custom Blocks Pro
1. [See release notes](https://github.com/studiopress/genesis-custom-blocks-pro/wiki/Releasing) for Genesis Custom Blocks Pro. It will [automatically](https://github.com/studiopress/genesis-custom-blocks-pro/pull/91) pull in the latest GCB free version from WP.org once that is live.

