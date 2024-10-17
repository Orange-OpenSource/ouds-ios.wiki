# About releases and buildes

## Production releases and builds

The production releases are tagged with semantic release / versioning notions. You may find `X.Y.Z` tags for production releases.
These tags are defined using the [GitHub releases](https://github.com/Orange-OpenSource/ouds-ios/releases).

The production builds are made using our [CI/CD pipeline](https://github.com/Orange-OpenSource/ouds-ios/wiki/5-%E2%80%90-About-the-CI-CD).
The builds are available through TestFlight.

```text
For example a release v0.4.0 will have a tag 0.4.0 and a release on GitHub
```

## Release candidates

We can make release candidats tags, without release. It means the release will come soon and is considered enoughs table.
We add the *-rc* suffix with an interer value in the end, starting by 1, and incremented by 1 at each step.

```text
For example a release candidate for version v0.4.0 will have a tag 0.4.0-rc1, then maybe 0.4.0-rc2, etc.
```

## Beta builds, snapshots tags

Our [CI/CD pipeline](https://github.com/Orange-OpenSource/ouds-ios/wiki/5-%E2%80%90-About-the-CI-CD) make nightly builds each night.
The builds are available through TestFlight. Snapshots tags are made for each builds: a `ci` tags and a `Test_Flight` tag. They are suffixed by the commit hash which has been pull for builds. In theory, a `ci` tag means the stuff has already be built, and the `Test_Flight` tag means the built has been uploaded. No releases on GitHub are created here, [only lightweight tags](https://github.com/Orange-OpenSource/ouds-ios/tags).

```text
For example a commit of hash 1ebf090fd64fc02e0a11c59296e3c32749e1351e will have two tags: ci/1ebf090 and Test_Flight/1ebf090
```

## Alpha builds

Our [CI/CD pipeline](https://github.com/Orange-OpenSource/ouds-ios/wiki/5-%E2%80%90-About-the-CI-CD) can make alpha builds using branches to pull and build.
The builds are available through TestFlight.
No tags nor release are done.