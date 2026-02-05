Before all, if you plan to add new components, contact the design team before so as to make them able to update their *Figma* kit then produce the evolutions in the JSON for the *tokenator*. Any improvement you bring without prior modifications by the design team can be lost in the next generation of tokens.

## Create an issue

We need to trace any modifications, that is the reason why we need issues.

> [!NOTE]
> You should [use the dedicated issue template](https://github.com/Orange-OpenSource/ouds-ios/issues/new?template=component_update.yml).

## Submit a clean pull request

You may have to update several parts of the library to have a good implementation of the components. 

> [!NOTE]
> Please, refer to [CONTRIBUTING](https://github.com/Orange-OpenSource/ouds-ios/blob/develop/.github/CONTRIBUTING.md) and [DEVELOP](https://github.com/Orange-OpenSource/ouds-ios/blob/develop/.github/DEVELOP.md).

## Things to not forget

### TokenatorConstants.swift

Be sure the versions defined in `TokenatorConstants.swift` are updated.
In addition, update the log methods in `TokenatorConstants+Logs.swift` to display new elements.

### Maintain tests

- Update if needed the UI and unit tests (to test rendering of components, tokens, etc.)
- Ensure every UI tests work and pass
- Ensure every unit tests work and pass
- Ensure every snapshots tests work and pass

> [!TIP]
> For a new component add the relevant unit / UI / snapshot tests

### Maintain the documentation

- Check the documentation of the Swift files is enough (Xcode preview, minimap MARK, comments, code samples, etc)
- Check the DocC catalogs are updated (code samples, how to use the components, etc).
- Update the CHANGELOG
- Update the AGENTS.md file with samples

### No warnings

- Check the SwiftLint does not through warnings nor errors
- Build locally using Xcode the documentation and check if some warnings appear

### Build alpha version or check locally

If needed, build an alpha release using the CI/CD pipeline job, or at least build locally the app with the update tokens and check modifications.

### Merge with a nice commit

Finaly, merge the things into *develop* with the _squash and merge commit_ mode, using *conventional commit messages* rules. If you bring breaking changes (i.e. remove or rename tokens, components or properties, thus breaking public API and retrocompatiblity), use the **!** symbol.
You should prefer *refactor* keyword if component is refactored, or *feat* if new component is added. If the changes are very small, maybe *chore* is enough, it is up to you and the code reviewers to define.

For example, for an update of component "OUDSButton" with internal changes, for issue number "abc" and pull request number "def":
```text
refactor: improve `OUDSButton` component (#abc) (#def)

Add details on the commit body about the changes
```

But if you break public API of the components:

```text
refactor!: improve `OUDSButton` component (#abc) (#def)

Add details in the commit body about non-breaking changes

BREAKING CHANGE: Add details in commit body about the breaking changes
```

And if the component is new:

```text
feat: add `OUDSButton` component (#abc) (#def)

Add details in the commit body about changes
```