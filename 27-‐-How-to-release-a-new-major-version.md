Release a new major version is sometimes relevant and needed, specially when public API are broken.
In addition, OUDS does not support older majors versions.
There are several steps to follow to make a new major release, and prepare hit before.

> [!NOTE]
> Here are criterias which imply to release a new major version:
> 1. public API break
> 2. source break (i.e. using a new version makes to source code not compilable)
> 3. behavior break (i.e. if a component or something else does not react or have the same rendering as before)

> [!CAUTION]
> Beware for point 1., for Apple, if a parameter had before a default value and not now, it is not seen as public API break.
> In addition, their tool find some breaks if new parameters have been added to inits or methods even with default values, which is, in the end, not breaking.

> [!TIP]
> We have a [script](https://github.com/Orange-OpenSource/ouds-ios/blob/develop/scripts/check-API-break.sh) to use to find some breaks, or not.

# 1. Keep CHANGELOG clean

Any entry in the CHANGELOG impliying a public break or a source break, must be identified and prefixed by a `**BREAKING:**` keyword.

For example:
```text
**BREAKING**: Semantic tokens of colors (tokens library v2.8) (https://github.com/Orange-OpenSource/ouds-ios/issues/1856)
```

# 2. Keep Git history clean

Any commit providing a public break or a source break must be identified and prefixed with a bang `!`, and in the commit message `BREAKING CHANGE:` with the details.

For example:
```text
refactor(🤖)!: update of tokens with library v2.8
Embeds tokens library version 2.8.

BREAKING CHANGE: Some semantic tokens of color have been removed, new semantic tokens of spaces have been added,
some component tokens of icon have been removed.
```

See for example [this commit](https://github.com/Orange-OpenSource/ouds-ios/commit/f8ad02e768eb2a75829964685d0eaa098785f343).

# 3. Update MIGRATION file

Add a new entry explaining how to make the migration from the last major version to the new one.
Explain criticity, before/after actions and context.

See for example [this entry](https://github.com/Orange-OpenSource/ouds-ios/blob/develop/MIGRATION.md#v230--v300).

# 4. Update the migration SKILL file

Add a new entry explaining for an AI agent how to make the migration. Keep explanations short and simple.

See for example [this entry](https://github.com/Orange-OpenSource/ouds-ios/blob/develop/skills/ouds-ios-guide-migration/SKILL.md#v230--v300).

# 5. In the release note, identify breaking changes

When you [generate the release note for the release on GitHub with the git-cliff pattern](https://github.com/Orange-OpenSource/ouds-ios/wiki/11-%E2%80%90-How-to-make-release-of-Swift-Package#publish-release-to-github), check if the breaking changes are identified in the dedicated section.

See for example the [release 2.0.0](https://github.com/Orange-OpenSource/ouds-ios/discussions/1495).

# 6. In the release announcement, use the release note and add details

In the release announcement, leave in "few words" sections the main changes.
Add special sections about API / source / behavior breaks and workarounds.

See for example [this release announcement](https://github.com/Orange-OpenSource/ouds-ios/discussions/1758).

# 7. Update tutorials

Because tutorials expose OUDS iOS codebases, they must be updated.
Move the codebase to the next major version, and update both dependency settings and locks for Xcode projects.