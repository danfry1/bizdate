# Releasing bizdate

A version tag publishes the package from CI through npm trusted publishing. No npm
token exists, and nothing is installable until a maintainer approves it with 2FA.

## Before tagging

1. Set `version` in `package.json` and move the changes under a
   `## [X.Y.Z] - YYYY-MM-DD` heading in `CHANGELOG.md`.
2. Merge that to `main` through a pull request and wait for CI on `main` to pass.

## Tag

On the merge commit on `main`:

```sh
git tag vX.Y.Z
git push origin vX.Y.Z
```

`.github/workflows/release.yml` then:

- checks the tag matches `package.json`;
- runs the full gate, builds, and checks the package's exports;
- stages the package on npm with provenance;
- creates the GitHub release with a CycloneDX SBOM.

A prerelease version (`1.2.0-beta.0`) goes to the `beta` dist-tag, never `latest`.

## Approve the staged version

```sh
npm stage list bizdate
npm stage download <id>    # inspect what will ship
npm stage approve <id>     # asks for 2FA
```

The **Staged Packages** tab on npmjs.com does the same.

## Check the release

```sh
npm view bizdate dist-tags versions --json
npm install bizdate@X.Y.Z && npm audit signatures    # in an empty project
```

Releases are immutable: once published, the tag and its files cannot change. Fix a
bad release with a new patch version.
