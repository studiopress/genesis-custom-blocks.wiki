If you only need to bump the WP 'Tested up to' version, and you don't need a full deployment:

1. Create a branch off `develop`, with a branch name starting with `bump-tested-up-to`. It could be `bump-tested-up-to/6.5`.
1. Bump the 'Tested up to' version.
1. Open a [PR](https://github.com/studiopress/genesis-custom-blocks/pull/131) with that commit.
1. In CI/CD there will be a job `approval-for-deploy-tested-up-to-bump`.
1. Approve that job.
1. CI/CD will deploy to wp.org `svn`, only updating that 'Tested up to' version. It won't edit any other file.