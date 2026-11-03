Until at least the version [v0.4.0](https://github.com/Orange-OpenSource/ouds-ios/releases/tag/0.4.0) of the project, the tokens were added manually in the code base. It was time consuming but we managed until now to deal all the tokens, test the architecture and stress it, and implement unit tests.

Since version after v0.4.1, we use an internal project, nicknamed "*tokenator*", based on [style-dictionary](https://github.com/amzn/style-dictionary) which will parse the JSON files outputed by *Figma* to Swift source code.

If you want to submit new tokens, you must follow these steps. If you need to merge the updates of the *tokenator*, read the dedicated section below.

# Tokenator updates integration

## Tokenator updates

Get the tokens, build the sources and sync them. A GitHub pull request must be created from *tokenator*.

## Pull, compile, run, check

First, pull the branch, compile the project and run the app. No warning must appear, all unit tests must pass.

## TokenatorConstants.swift

Be sure the versions defined in `TokenatorConstants.swift` are updated.
In addition, update the log methods in `TokenatorConstants+Logs.swift` to display new elements, and the unit tests to check their format.

## Maintain tests

Then, check if tokens have been removed, renamed, updated or added.
Unit tests for removed tokens must be removed or updated.
Unit tests for renamed tokens must be renamed.
Unit tests of updated should still pass. If tests fail, check why and see with design team if this is expected or if tests must be updated.
Add unit tests for added tokens.

All UI tests must pass locally. If not, see with the design team why the tokens changed.
All unit tests must pass locally. If raw tokens unit tests don't pass, check why, maybe there are discrepancies in values. If semantic tokens or component tokens unit tests don't pass, it could mean there are issues in overridings or in protocols definitions. You will have to check why.

All snapshot tests must pass. If not, se with the design team why and if it is expected. Update snapshots if needed.

The GitHub Action CI/CD can help you also for build, linte and tests things.

> [!TIP]
> Tests are here to check plenty of things; range of values, types of values, relationships between values, capability to override tokens, etc.
> Tests can also check the visual look and feel, and the components behaviors.

## Maintain CHANGELOG

After that, update the CHANGELOG.
Add the suitable entries in the version section: renamed and updated tokens must be listed in "Changed" section. Removed tokens must be listed in "Removed" sections. Added tokens must be listed in "Added" sections. In a few words, this is *keep a changelog* best practices.
For each line of the CHANGELOG dedicated to this update, refer the *tokenator* timestamp, for example:

```text
- [Library] Update `color` semantic tokens  (tokens libraries Core v1.9, System v2.2) 
```

If public API is broken (i.e. rename or removal of tokens), not it in changelog (with **BREAKING**) and in commit history (with a !).

## Maintain documentation

Check if the source code documentation needs to be updated: do not refer to removed tokens, update names of renamed ones.
Update DocC catalogs, Swift doc, README, etc.

Do not forget to update the documentation so as to precise the version of the tokens library you used.
The [update-tokens-library-version.sh script](https://github.com/Orange-OpenSource/ouds-ios/blob/develop/scripts/update-tokens-library-version.sh) does the job using a Swift file containing versions.
If you want to change versions, look for the "🧬" symbol; version are displayed in documentation in several locations.

## Build alpha version or check locally

If needed, build an alpha release using the CI/CD pipeline job, or at least build locally the app with the update tokens and check modifications.

## Merge with a nice commit

Finally, merge the things into *develop* with the _squash and merge commit_ mode, using *conventional commit messages* rules. If you bring breaking changes (i.e. remove or rename tokens thus breaking public API and retrocompatiblity), use the **!** symbol.
You should prefer *chore* keyword or *refactor* keyword. Prefer *refactor* if tokens have been added, removed or renamed. 

For example, for an update of raw tokens values of opacity applying tokenator outputs related to PR 225
```text
chore(🤖): update `opacity` raw tokens (#225)
```

For example, for the case where tokens have been renamed or removed, breaking public API:
```text
refactor(🤖)!: update `opacity` raw tokens (#225)
```

If you know what is the design kit revision, add it in the commit body, like:

```text
chore(🤖): update `update `opacity` raw tokens (#225)
``` 

The 🤖 is just to have fancy Git history.

> [!TIP]
> Feel free to add tokens libraries versions in commit message and timestamp.

## Danger zone

> [!CAUTION]
> **Keep in mind there are limitations because of _Figma_ and some operations cannot be automated. For further details [go to this wiki section](https://github.com/Orange-OpenSource/ouds-ios/wiki/23-%E2%80%90-Figma-troubleshooting)**.
> _Multiple_ or _composite_ tokens may need to be updated manually.

> [!CAUTION]
> In addition, if semantic or component tokens have been added in generated files the associated protocols must be updated.

> [!CAUTION]
> If tokens have been renamed or removed, it could mean the public API is broken.
> You can ensure the retrocompatiblity by keeping the old version and the new one, or keep only the new one. But notify of these breaking changes in the CHANGELOG bu increasing the X version, and highlight this break in the Git history (see [these rules](https://www.conventionalcommits.org/en/v1.0.0/) or refer to our [DEVELOP](https://github.com/Orange-OpenSource/ouds-ios/blob/develop/.github/DEVELOP.md#commits-changelog-release-note-versioning)).

# Submit new tokens from scratch

Before all, if you plan to add new tokens, contact the design team before so as to make them able to update their *Figma* kit then produce the evolutions in the JSON for the *tokenator*. Any improvement you bring without prior modifications by the design team can be lost in the next generation of tokens.

## Create an issue

The *Token Update Request* GitHub issue template can help you when you will [create the issue asking for tokens updates](https://github.com/Orange-OpenSource/ouds-ios/issues/new?template=token_update.yml)

## Submit a clean pull request

You may have to update several parts of the library to have a good implementation of the tokens. Please, refer to [CONTRIBUTING](https://github.com/Orange-OpenSource/ouds-ios/blob/develop/.github/CONTRIBUTING.md) and [DEVELOP](https://github.com/Orange-OpenSource/ouds-ios/blob/develop/.github/DEVELOP.md).

### For raw tokens

You will find several types of files for raw tokens you should update:
* First, the "values files": they contain extensions of _Swift enum_ gathering the tokens ; values are defined there
* Then, the "type aliases" files: they contain type aliases so as to keep consistancy between the design system / Figma grammar and the library
* And also the "declarations" files: they contain the declarations of the _Swift enum_ types which will contain the values
* Finaly, the "composites" files: to gather definitions of composite tokens (i.e. tokens with several properties)

In most of cases, only the *value files* will be updated.

The *tokenator* will generate and submit only values files ; that is the reason why declarations, composite types and type alaises have been defined elsewhere.

Do not forget to update the unit tests. If a token has been renamed, rename the test case and refactor its body. If a token has been removed, remove the associated tests. If a token has been added, add the same tests as the others.

The "values files" can be "+Values" files with the values of the tokens, updated by the tokenator, or "+Composites" files with composite tokens the tokenator is not (yet) able to manage.

In few words, raw tokens are just universes of raw values.

### For semantic tokens

You will find several types of files for semantic tokens you should update:
* First, the "values files": it contains semantic tokens declarations as protocols (*Core/Tokens/SemanticTokens/Sources/Values*)
* Then, the "type aliases" files: they contain type aliases so as to keep consistancy between the design system / Figma grammar and the library (*Core/Tokens/SemanticTokens/Sources/TypeAliases*)
* And also the "multiple files": they contain definitions of objects wich have pair of semantic tokens (for light and dark color schemes, or compact and regular size classes) ; you might need to add new types but not sure
* And the definitions of the tokens values inside theme modules, find some e.g. at *Themes/Orange/Sources/Values/SemanticTokens*.
* If you add new token group, a new provider must be defined and maybe added in the `OUDSTheme`
* You may also in that case to declare protocols and manage tokens providers in *Core/OUDS/Source/OUDSTheme/TokensProviders.swift*.
* Update the unit tests, mainly at *Core/Themes/Orange/Tests/Values/SemanticTokens*: define token provider, add to mock theme, add more test cases after override of tokens
* Update the documentation (e.g. *OUDSTokensSemantic* or *OUDSThemesOrange* DocC files)

Need inspiration? Have a look [on that commit](https://github.com/Orange-OpenSource/ouds-ios/commit/9aa2d12274ee74d488d8120a34a8a7cc025a1c40).

Do not forget to update the unit tests. If a token has been renamed, rename the test case and refactor its body. If a token has been removed, remove the associated tests. If a token has been added, add the same tests as the others.

In few words, semantic tokens are just object used in higher levels pointing to lower levels tokens; the raw ones, associated to raw values

### For component tokens

You will find several types of files for component tokens you should update:
* First, the "values files": it contains component tokens declarations as protocols (*Core/Tokens/ComponentTokens/Sources/Values*)
* Then, the implementations in providers to expose through the protocol the tokens. Related to themes, find some e.g. at *Themes/Orange/Sources/Values/ComponentTokens*.
* If you add new token group, a new provider must be defined and maybe added in the `OUDSTheme`
* You may also in that case to declare protocols and manage tokens providers in *Core/OUDS/Source/OUDSTheme/TokensProviders.swift*.
* Update the unit tests, mainly at *Core/Themes/Orange/Tests/Values/ComponentTokens*: define token provider, add to mock theme, add more test cases after override of tokens
* Update the documentation (e.g. *OUDSTokensComponent* DocC file)
 
Do not forget to update the unit tests. If a token has been renamed, rename the test case and refactor its body. If a token has been removed, remove the associated tests. If a token has been added, add the same tests as the others.

In few words, components tokens are just object used in higher levels pointing to lower levels tokens (semantic or raw ones).

Need inspiration? Have a look [on that commit](https://github.com/Orange-OpenSource/ouds-ios/commit/c93eb5586a4afb50717f2e526420256bfce711a0) for example.

### Maintain documentation

Do not forget to update the documentation so as to precise the version of the tokens library you used.
The [update-tokens-library-version.sh script](https://github.com/Orange-OpenSource/ouds-ios/blob/develop/scripts/update-tokens-library-version.sh) does the job using a Swift file containing versions.
If you want to change versions, look for the "🧬" symbol; version are displayed in documentation in several locations.