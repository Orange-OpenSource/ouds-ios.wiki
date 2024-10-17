# The Swift Package

The OUDS iOS library provides a library as a *Swift Package* so as to let users (i.e. developers) to integrate the library inside Xcode.
It is not planned (yet) to expose the library as *XCFramework* or *Pod*.

This package contains several modules with their own responsabilities and hierarchy.

## OUDS

The OUDS library contains high level utilities and objects.
It contains also the `OUDSTheme`, which can be seen as an abstract theme, a contract, to implement for white label themes for example.

## OUDSModules

This library will contain in the futur the modules exposed by the library, i.e. packs of components and features.

## OUDSComponents

This library contains the components exposed by the OUDS package, i.e. buttons, etc.

## OUDSTokensComponent

This library may contain tokens of components, nothing yet.

## OUDSThemesInverse

This library contains the inverse theme, i.e. a kind of dark mdoe theme for specific use cases and apps.

## OUDSThemesOrange

This library exposes the Orange brand theme, as a default theme for subtheme.

## OUDSTokensSemantic

This library contains all the semantic tokens, used by components pointing to raw tokens.

## OUDSTokensRaw

This library contains all the raw tokens, i.e raw values to apply on components through semantic tokens.

## OUDSFoundations

This library contains the foundations objects and utils

## Dependency chart

```mermaid
flowchart TD
    A(OUDS) --> B(OUDS Tokens Component)
    A(OUDS) --> C(OUDS Tokens Semantic)
    A(OUDS) --> D(OUDS Tokens Raw)
    E(OUDS Modules) --> F(OUDS Components)
    F --> B
    F --> A
    G(OUDS Themes Inverse) --> H(OUDS Themes Orange)
    H --> A
    B --> C
    C --> D
    D --> I(OUDS Foundations)
```

# The showcase app

Today the project contains a demo application exposing the features provided by the library. In the future this project will be move elswhere, inside an internal forge so as to be able the application with open source public content (this library) and also private assets which should not be exposed

# The tokens

Tokens can be seen as atomic elements (but not with the same definition as in atomic design like the [Orange Design System implementation](https://github.com/Orange-OpenSource/ods-ios/)).

A *raw token* contains a raw value, like a dimension, a color, a size. We use here the smallest primitive type possible for several reasons. First, they will have a lower memory fingerprint (much better to save hunderds of hexadecimal strings compared to SwiftUI Color obbjects). In addition, because we splitted tokens in protocols / enums, and make implemention in extensions, and allow overriding, we are constrained to use @objc runtime which force us to use Objective-C compatible types. Having less code, not complex, will help the tokenator (the tool generated Swift source code from Figma JSON) to provide Swift sources in the near future.

A *semantic token* points to a raw token, and is used by components. A semantic token brings meanings, higher level notions. For example, a raw token can be a "red color", and a semantic token pointing to it can be a "danger information color".

# The themes

A theme is, a fact, a big massive bucket of semantic tokens. We choose to pack all semantic tokens in protocols, so as to force any theme to manage them. Because Swift does not have notions of abstract classes compared to Kotlin, we have choosen to define an `OUDSTheme` which can be considered like an almost-abstract class.

Then, a white label them may just inherit from this class and override the tokens it needs.
The real, default theme to use, will be the `OrangeTheme` providing in its module brand colors and overriding some tokens with the suitable values. In fact, because the `OUDSTheme` and the `OrangeTheme` are isolated, the `OUDSTheme` cannot get the Orange brand colors, so some tokens cannot be defined at that level but remaing overridable in the subclass.

