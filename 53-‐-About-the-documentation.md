# Build and upload assets

We explained in the [DEVELOP file](https://github.com/Orange-OpenSource/ouds-ios/blob/develop/.github/DEVELOP.md#documentation) and [the release README](https://github.com/Orange-OpenSource/ouds-ios/tree/develop/docs_release#about-documentation) how the documentation is managed.

In fact, the OUDS project contains mainly the iOS library exposed as a Swift Package, which contains several targets.
The documentation based on *doccarchives* can be generated using the [swift-docc-plugin](https://github.com/swiftlang/swift-docc-plugin) and a custom script sending assets to GitHub Pages.

To run the script:
```shell
# Replace X.Y.Z by your versions numbers
./generateWebDocumentation.sh --libversion=X.Y.Z --usegit
```

Use of UIKit must be onbuild-time conditioned. The possibility to merge all targets is still experimental.
More details at [#626](https://github.com/Orange-OpenSource/ouds-ios/discussions/626).