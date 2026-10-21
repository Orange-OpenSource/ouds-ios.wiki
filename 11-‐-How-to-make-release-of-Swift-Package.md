## Steps

Here are all the steps to follow when releasing a new version of OUDS iOS.

- [Make earlier release](#make-earlier-release-alpha-beta-release-candidate)
- [Prepare release](#prepare-release)
- [Update documentation](#update-documentation)
- [Update wiki](#update-wiki)
- [Build XCFramework objects](#build-xcframework-objects)
- [Release](#release)
  * [Update Git main branch](#update-git-main-branch)
  * [Publish release to GitHub](#publish-release-to-github)
- [Prepare Next Release](#prepare-next-release)

## Make earlier release (alpha, beta, release candidate)

You must comply with [semantic versioning rules](https://semver.org/).
Choose the type of early release you want:
- If you think the current *develop* code base will be almost equal to the next release make a *release candidate* (preferred)
- If your users need a beta version and ask for it, make a *beta release*
- If your users need an alpha version and ask for it, make a *alpha release*

These tags must be done on *develop* branch.

> [!TIP]
> For example, given a future x.y.z. version 1.2.3, 
> a release candidate n°1 will be tagged 1.2.3-rc.1,
> a beta n°1 will be tagged 1.2.3-beta.1,
> an alpha n°1 will be tagged 1.2.3-alpha.1

The *snapshot* tag (x.y.z-SNAPSHOT) is not used in this project, only *SNAPSHOT*, moved each night if needed to the last commit.

> [!CAUTION]
> These notions of alpha and beta releases are not the same as
> the alpha builds (i.e. build a feature branch without tags) and
> the beta builds (i.e. in OUDS context nightly builds tagged with "ci" and "Test_Flight" suffixes in the [design toolbox repo](https://github.com/Orange-OpenSource/ouds-ios-design-system-toolbox)).

> [!NOTE]
> __Beta and release candidate tags__ (i.e. x.y.z-beta.* and x.y.z-rc.*) must be done on develop branch
>
> **Alpha tags** can be done on feature branch or develop branch depending to the context.

## Prepare release

> [!TIP]
> We use here CLI for Git operations, but of course you are free to use GUI tools.
> Below are explained the steps and main things to do.

> [!NOTE]
> Do not forget to update your dependencies before generating the SBOM

- Create a branch named `prepare-release` to prepare the new release for OUDS iOS version X.Y.Z.

    ```shell
    git checkout -b prepare-release develop
    ```

- Switch to this branch and apply following changes:
    
    - Update the changelog.

    ```
    \## [Unreleased]\(https://github.com/Orange-OpenSource/ouds-ios/compare/P.Q.R...develop)
    ```
     to

    ```
     \## [X.Y.Z]\(https://github.com/Orange-OpenSource/ouds-ios/compare/P.Q.R...X.Y.Z) - YYYY-MM-dd
    ```
    where P.Q.R is the previous version tag, X.Y.Z the version we are releasing, and YYYY-MM-dd the date.

    - Update the SBOM

    ```shell
    bundle exec fastlane update_sbom
    ```

> [!IMPORTANT]
> Keeping up-to-date the SBOM and check for vulnerabilities is important for both software quality, users trust and legal obligations like the Cyber Resilience Act or NIS2.

Keep the SBOM somewhere so as to add it in release artifacts in the end.

- Update also the displayed versions of themes and components

    ```shell
    cd scripts && ./updateTokensLibraryVersion.sh && cd ..
    ```

- Verify the changes mentioned above, then commit and push.

- Create a new pull request named `Prepare release X.Y.Z` on GitHub to merge your branch into `develop`.

- Review and merge this pull request on GitHub using **squash and merge commits strategy**. Delete your old temporary branch.<br /><br />

## Update documentation

The documentation tool in use is [Swift DocC](https://www.swift.org/documentation/docc/) ; we use the [swift-docc-plugin](https://github.com/swiftlang/swift-docc-plugin) to produce documentation from the codebase and generate HTML assets for static websites.
Of course the doccarchives can be created from Xcode.

To update the online documentation run the script `generateWebDocumentation.sh`.
The documentation is stored in the dedicated GitHub repository [ouds-ios-documentation](https://github.com/Orange-OpenSource/ouds-ios-documentation) so as to avoid to have the documentation increasing the size of the repository. It can have an impact for users who want to download the OUDS Swift Package as dependency for their project.

```shell
cd scripts && ./generateWebDocumentation.sh --libversion=X.Y.Z --usegit --nozip
```

Keep in mind everything is stored in _/tmp_ folder with the execution timestamp, thus if you asked for a ZIP archive or want to get the generated files, look for files named "ouds-docs".

The plugin produces a lot of files, a lot. For example for our v2.3.0, more than 82,058 files have been created for a ZIP archive of about +120 MB.
Thus, keeping all versions of the documentation is a non-sense, no one will read it and it will increase the size of the branch in our VCS tool, consuming a lot of bandwidth, and reaching limits of Git to handle large amounts of file. We would like to avoid to force developers to define a specific Git configuration to handle such massive branch.

We prefer to build ZIP documentation and _Xcode_ _doccarchives_ to add as artifacts of releases.
Thus, the online version of the documentation is for the last release, and each release in GitHub contains _doccarchive_ files generated through _Xcode_ and ZIP of HTML files picked from the *gh-pages*.

> [!NOTE]
> When the documentation has been updated (i.e. repository update and live on GitHub Pages), create a release for the documentation.
> Just define a tag (cryptographically signed if possible) and a release title with the same tag as the package (i.e. X.Y.Z)

## Update wiki

Some pages of [the wiki](https://github.com/Orange-OpenSource/ouds-ios/wiki) may need to be updated:
- [Number of tokens and objects in FAQ](https://github.com/Orange-OpenSource/ouds-ios/wiki/0-%E2%80%90-FAQ-(Frequently-Asked-Questions)#how-many-tokens-and-components-ouds-ios-provides)
- [Availability of API](https://github.com/Orange-OpenSource/ouds-ios/wiki/01-%E2%80%90-Available-API)
- [Page of themes](https://github.com/Orange-OpenSource/ouds-ios/wiki/31-%E2%80%90-About-the-themes#available-themes)
- [Page of components](https://github.com/Orange-OpenSource/ouds-ios/wiki/33-%E2%80%90-About-the-components)
- [Page of modules](https://github.com/Orange-OpenSource/ouds-ios/wiki/32-%E2%80%90-About-the-modules)
- [Details about hacks for Figma](https://github.com/Orange-OpenSource/ouds-ios/wiki/23-%E2%80%90-Figma-troubleshooting)

## Build XCFramework objects

Some users need, instead of the source code exposed through the repository with Swift Package Manager, an XCFramework.
Run the command line below:

```bash
./scripts/build-xcframework.sh X.Y.Z
```

It will generate in the _dist_ folder the two XCFramework objects, its SHA256 checksum and a readme.
Compress all these elements into one *OUDS-iOS-$TARGET-X.Y.Z-XCFramework.zip* archive. It must be added in the release and given to the users.
`$TARGET` here should be clear, like `OrangeSosh` for the XCFramework embeding Orange and Sosh themes, or `Orange` for the one with Prange and Orange Compact themes.

## Release

### Update Git main branch

- Create a new pull request named `Release X.Y.Z` on GitHub to merge `develop` into `main`. Add in the description the CHANGELOG for this new version. Thus GitHub will automatically make the links and display the PR in the mentioned issues.

- Review and merge this pull request on GitHub. The merge strategy must be a **simple merge without squash of commits**, i.e. "create a merge commit". 

> [!NOTE]
> In fact rebase should be used to align feature branches with default one, and squash should be used when needed for work branches. 

In the _merge commit_ message add the changelog, the authors and the details. Thus GitHub makes links automatically between commits, PR and GitHub issues. To do that, copy/paste the content of the changelog (after the version line) and uncomment (i.e. remove # symbols) lines. Thus if in the commit message body any issue is referenced, it will appear in the associated issue. Do not forget also to add people as co-authors if needed. **Remember, do not squash nor rebase but only merge commit**.

Below is an example of what should be a merge commit in `main` branch for a release (ignore of course // lines, see [this commit for example](https://github.com/Orange-OpenSource/ouds-ios/commit/4b68bdb021c426d5e001b6c4fc3e200e2a19db28)):

```text
Version 3.2.0 (#113) // [DO NOT ADD THIS COMMENT] <--- Commit title, #113 is PR nummber, GitHub suggests it

// [DO NOT ADD THIS LINE] Below is commit body, keep an empty line
Release of version 3.2.0
Embeds token libraries:
- Core OUDS version: 1.11.0
- Core Orange version: 1.2.0
- Brand Orange version: 2.7.0
- Core Sosh version: 1.4.0
- Brand Sosh version: 2.7.0
- Core Wireframe version: 1.5.0
- Brand Wireframe version: 2.7.0
- Brand Orange Compact version: 2.7.0

See below the full CHANGELOG details.

// [DO NOT ADD THIS LINE] Keep also an empty line above
// [DO NOT ADD THIS LINE] And copy/paste changelog without #
Added:
- [Tests] Add UI regression tests using snapshot comparisons with *swift-snapshot-testing* tool ([#78](#78))
- [DesignToolbox] Display fake components for elevation rendering tests

Changed:
- [Library] Split raws, semantics and components tokens definitions and also values, composites and type aliases
- [DesignToolbox] Improve Fastlane alpha build notifications

Removed:
- [Library] Remove Z Index tokens for elevations ([#109](#109))

Fixed:
- [Library] Fix some typos in documentation ([#89](#89))

// [DO NOT ADD THIS LINE] Add in co authors anyone working on the commits being merged, add the ones who contributed (copy-paste if too lazy, use the ones you need)
Co-authored-by: Benoit Suzanne <benoit.suzanne@orange.com>
Co-authored-by: Pierre-Yves Lapersonne <pierreyves.lapersonne@orange.com>
Co-authored-by: Ludovic Pinel <ludovic.pinel@orange.com>
Co-authored-by: boosted-bot <boosted-bot@users.noreply.github.com>
Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
```

You can also [look inside this commit](https://github.com/Orange-OpenSource/ouds-ios/commit/5ce9b68aa03304fef91fc45ef43a379b4f22f98b) for example.

### Publish release to GitHub

> [!CAUTION]
> Prefer creating a tag locally to cryptographically sign it (if you used for example GPG).
> Keep in mind the project uses GitHub immutable release: when the release is done the tag will be blocked
> and the associated release won't be editable. The tag won't be usable then.
>

> [!NOTE]
> **Release tags (i.e. x.y.z) must be done on main branch**

- Define the ZIP archive of the documentation by compressing all doccarchives files into one ZIP, and add it in artifact. The doccarchives to compress must be exported from the Xcode pane after documentation build. Name the archive *ouds-doccarchive.zip*.

- (optional but recommended) Sign the archive with GPG to get the ouds-doccarchive.zip.asc file

```shell
gpg --armor --detach-sign ouds-doccarchive.zip
# Or if you have several keys, choose the one you need
# gpg --local-user KEY_ID --armor --detach-sign ouds-doccarchive.zip
```

- Export from documentation build the discovery, onboarding and lime tutorials and rename them to *Tutorial-discovery.doccarchive.zip*, *Tutorial-onboarding.doccarchive.zip* and *Tutorial-lime.doccarchive.zip*.

- (optional but recommended) Sign the archives with GPG to get the .asc files for the tutorial zip files.

```shell
gpg --armor --detach-sign Tutorial-discovery.doccarchive.zip
gpg --armor --detach-sign Tutorial-onboarding.doccarchive.zip
gpg --armor --detach-sign Tutorial-lime.doccarchive.zip
# Or if you have several keys, choose the one you need
# gpg --local-user KEY_ID --armor --detach-sign Tutorial-discovery.doccarchive.zip
```

- Clone the [wiki](https://github.com/Orange-OpenSource/ouds-ios/wiki) (available at https://github.com/Orange-OpenSource/ouds-ios.wiki.git), compress its content as ZIP, rename to *ouds-ios.wiki.zip*

- (optional but recommended) Sign the archive with GPG to get the ouds-ios.wiki.zip.asc file

```shell
gpg --armor --detach-sign ouds-ios.wiki.zip
# Or if you have several keys, choose the one you need
# gpg --local-user KEY_ID --armor --detach-sign ouds-ios.wiki.zip
```

- From previous release get wiki assets first, update them if nedded, then sign it like wiki archive (optional but recommended)

- Go to [GitHub Releases](https://github.com/Orange-OpenSource/ouds-ios/releases).

- With the XCFramework ZIP archive created previously (containing global .xcframework, its SHA256 checksum and Markdown info file), sign it.

```shell
gpg --armor --detach-sign OUDS-iOS-OrangeSosh-X.Y.Z-XCFramework.zip
gpg --armor --detach-sign OUDS-iOS-Orange-X.Y.Z-XCFramework.zip
# Or if you have several keys, choose the one you need
# gpg --local-user KEY_ID --armor --detach-sign OUDS-iOS-OrangeSosh-X.Y.Z-XCFramework.zip
# gpg --local-user KEY_ID --armor --detach-sign OUDS-iOS-Orange-X.Y.Z-XCFramework.zip
```

- Same thing for the SBOM

```shell
gpg --armor --detach-sign SBOM.json
# Or if you have several keys, choose the one you need
# gpg --local-user KEY_ID --armor --detach-sign SBOM.json
```

- Click on `Draft a new release`.

- Chose a previously cryptographically signed Git tag (X.Y.Z), or if not create new one (following semantic versioning principles)

- Add release notes and verify using the preview tab. Use *git-cliff* to build the release note to copy/paste in the release description

    ```shell
    # Where X is the previous tag and Y the new freshly created tag or HEAD
    # Run in main branch of course.
    git-cliff --config .github/cliff.toml --output RELEASE_NOTE.md X..Y
    ```

> [!TIP]
> X can be a commit hash or the last tag for example.
> Y should be HEAD or the new tag if it exists
> Run this command on main branch.    

- Upload all artifacts (zips and .asc files): wiki, wiki assets, documentation archive, 3 tutorials, XCFramework

- Publish the release

A bit lost? Quite simple: [look this release and do the same thing](https://github.com/Orange-OpenSource/ouds-ios/releases/tag/3.1.0).

> [!Important]
> You must make a release of the OUDS Swift Package before app release so as to make the app point to the stable tag

## Prepare next release

- Create a branch named `prepare-new-release` to prepare the new release for OUDS iOS version U.V.W.

- Switch to this branch and apply following changes:
    
    - Update the changelog.
    
    Add a section like:
     ```
    \## [Unreleased]\(https://github.com/Orange-OpenSource/ouds-ios/compare/X.Y.Z...develop)
    ```
    - Commit your modifications
    - Push them to the repository
    - Create a new pull request named `Update release U.V.W` on GitHub to merge your branch into `develop` 
    - Review and merge this pull request on GitHub **using merge + squash strategy**<br /><br />

