# Steps
1. Bump version: `npm --no-git-tag-version version patch|minor|major` (auto tag will be `vx.y.z`, want just `x.y.z`)
1. Commit changes
1. Add tag: `git tag x.y.z`
1. Push commits and tag: `git push && git push --tags`
1. Sync `master` to `develop`
1. Make release notes: Github repo > Releases > Tags > 3 dots on the tag you want > Create Release > Fill in release notes
1. Get feedback on notes
1. Release on npm: `npm publish`

# Testing on a local package manager

1. Publish on Verdaccio in the terminal: `verdaccio`
1. In DRC
    1. `npm run publish`
    1. `npm publish --registry http://localhost:4873`
1. File locations (if you want to delete things)
    1. Verdaccio config: `/Users/USERNAME/.config/verdaccio/config.yaml`
    1. Verdaccio package storage: `/Users/USERNAME/.local/share/verdaccio/storage`
1. Test release on Verdaccio
    1. Change `test-app` to point to Verdaccio