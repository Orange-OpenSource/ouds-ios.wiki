# Context

Because we work on GitHub, we use GitHub Actions and provided runners for our CI/CD pipeline.
In fact, the "CD" part is done in our internal GitLab (to keep private certificates), but the "CI" part is done on GitHub side.
However unlike our internal solutions where we manage everything (e.g. local runner) or almost evreything (e.g. local shared runner), this is not the case with GitHub where we use their own runners today. Thus, the changes which can be done on the runners can impact us.

# Troubleshooting guide

## Swiftlint errors in GitHub Actions workflow but not locally

We use the [SwiftLint GitHub Action](https://github.com/cirruslabs/swiftlint-action) to trigger *SwiftLint* in our sources and integrate the results in our codebase preview. But it is possible to have errors in GitHub Actions even if no error occurred locally on our computers. This is possible because we do not manage which version of _SwiftLint_ is used in the GitHub Action.
To check if there are inconsistency with _SwiftLint_, here are some steps:
1. Supposing GitHub Actions uses the latest version of _SwiftLint_, check which is [the last release](https://github.com/realm/SwiftLint/releases/tag/0.62.2)
2. Then upgrade your local _SwiftLint_ (see [[DEVELOP](url)](https://github.com/Orange-OpenSource/ouds-ios/blob/develop/.github/DEVELOP.md#technical-preconditions))
3. Then run SwiftLint (see [DEVELOP](https://github.com/Orange-OpenSource/ouds-ios/blob/develop/.github/DEVELOP.md#linter)) locally. You should see new errors, maybe the same as the ones in GitHub side
4. Fix errors, update version of _SwiftLint_ to use in DEVELOP, commit and push, and check if problem solved 

