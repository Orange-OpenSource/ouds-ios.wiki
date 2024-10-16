# How to update tokens

Until at least the version [v0.4.0](https://github.com/Orange-OpenSource/ouds-ios/releases/tag/0.4.0) of the project, the tokens were added manually in the code base. It was time consuming but we managed until now to deal all the tokens, test the architecture and stress it, and implement unit tests. In a near future we will sue an internal project, nicknamed "tokenator" which will parse the JSON files outputed by *Figma* to Swift source code.

If you want to submit new tokens, you must follow these steps.

## Create an issue

The *Token Update Request* issue template can help you when you will [create the issue asking for tokens updates](https://github.com/Orange-OpenSource/ouds-ios/issues/new?template=token_update.yml)

## Submit a clean pull request

You may have to update several parts of the library to have a good implement of the tokens

### For raw tokens

You will find several types of files for raw tokens you should update:
* First, the "values files": they contain extensions of _Swift enum_ gathering the tokens ; values are defined there
* Then, the "type aliases" files: they contain type aliases so as to keep consitancy between the design system / Figjam grammar and the library
* And also the "declarations" files: they contain the declarations of the _Swift enum_ types which will contain the values
* Finaly, the "composites" files: to gather definitions of composite tokens (i.e. tokens with several properties)

The tokenator will generate and submit only values files ; that is the reason why declarations, composite types and type alaises have been defined elsewhere.

The "values files" can be "+Values" files with the values of the tokens, updated by the tokenator, or "+Composites" files with composite tokens the tokenator is not (yet) able to manage.

Do not forget to update the unit tests. If a token has been renamed, rename the test case and refactor its body. If a token has been removed, remove the associated tests. If a token has been added, add the same tests as the others.

In few words, raw tokens are just universes of raw values.

### For semantic tokens

You will find several types of files for semantic tokens you should update:
* First, the "values files": it contains semantic tokens declarations and definitions as protocols
* Then, the "type aliases" files: they contain type aliases so as to keep consitancy between the design system / Figjam grammar and the library
* And also the "multiple files": they contain definitions of objects wich have pair of semantic tokens (for light and dark color schemes, or compact and regular size classes)

Do not forget to update the unit tests. If a token has been renamed, rename the test case and refactor its body. If a token has been removed, remove the associated tests. If a token has been added, add the same tests as the others.

In few words, semantic tokens are just object used in higher levels pointing to lower levels tokens; the raw ones, associated to raw values