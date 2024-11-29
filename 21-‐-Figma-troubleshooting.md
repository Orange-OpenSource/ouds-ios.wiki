# Context

The design team behind OUDS uses *Figma* to define the tokens (i.e. the configuration variables used across themes for components) and components.
However even if the tool does not have the needed features, some concepts have been designed by the designers team to match the needs of *Orange Unifed Design System*, and we need in the iOS development side to find workarounds.

# Tokens with multiple values

First, in the UI kit, some tokens have been designes to contain several values depending to what we call on iOS the *color scheme* (i.e. light mode or dark mode) and the *size class* (i.e. regular or compact mode, the *viewport* for web front).

Here are the tokens families which depend to the color scheme:
- color semantic tokens (wrapped in `MultipleColorSemanticTokens`)
- elevation semantic tokens (wrapped in `MultipleElevationCompositeRawTokens`)

Here are the tokens families which depend to the size class:
- font letter spacing semantic tokens (wrapped in `MultipleFontLetterSpacingSemanticTokens`)
- font line height semantic tokens (wrapped in `MultipleFontLineHeightSemanticTokens`)
- font size semantic tokens (wrapped in `MultipleFontSizeSemanticTokens`)
- size semantic tokens (wrapped in `MultipleSizeSemanticTokens`)
- space semantic tokens (wrapped in `MultipleSpaceSemanticTokens`)
- typography semantic tokens (wrapped in `MultipleTypographyCompositeRawTokens`)

Because *Figma cannot manage such "multiple" tokens, it produces only the variables to use suffixed by _Light_ and _Dark_ for color-scheme-related tokens, and suffixed by _Mobile_ and _Tablet_ for size-class-related tokens. The *tokenator* then parses the JSON *Figma* outputs and generates these suffixed Swift variables. The devlopment team in its side will keep up-to-date the "multiple" tokens wrapping the values to use.

Any "multiple" token is declared in a "Multiple" protocol. For example, `MultipleColorSemanticTokens` are all declared in `ColorMultipleSemanticTokens`. The color semantic tokens to use (i.e. of type `ColorSemanticToken`) are all declared in `ColorSemanticTokens`.