## Release the WP.org plugin version (updates from WP.org, deployed using SVN)
1. Create a branch `release/x.x.x` off `develop`.
1. Bump the plugin version.
1. Open a PR to `develop`. CI/CD will fail if the version isn't bumped in the right places. (If you have already merged version bumps to develop, you can skip steps 1-3.)
1. [Draft](https://github.com/studiopress/genesis-custom-blocks/releases/new) a new release, tagging the commit you want to release in the 1.2.3 format.
1. Publish that release.
1. Approve the svn-deploy step in Circle CI and wait for CI/CD to deploy to [wp.org svn](https://plugins.svn.wordpress.org/genesis-custom-blocks/).
1. You will need to log in at https://wordpress.org/plugins/genesis-custom-blocks (talk to your team for access if needed), click the "This plugin has a pending release that requires confirmation" banner on the plugin page, and approve the release.


## Release the WPE plugin version (updates from WPE servers)
1. Download the WPE zip and the `info.json` files created under the CircleCI 'zip' artifacts tab for the tagged release commit. Important to use the zip from the WPE folder, not the WP.org one (which is for testing purposes only).
1. Use the guide in #wpe-wordpress-plugins in WPE Slack to [release internally](https://wpengine.slack.com/archives/C07PNT83XR9/p1791390617181649).

## Release Genesis Custom Blocks Pro
1. [See release notes](https://github.com/studiopress/genesis-custom-blocks-pro/wiki/Releasing) for Genesis Custom Blocks Pro. It will [automatically](https://github.com/studiopress/genesis-custom-blocks-pro/pull/91) pull in the latest GCB free version from WP.org once that is live.

