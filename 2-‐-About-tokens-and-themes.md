# The themes

A theme is, a fact, a big massive bucket of semantic tokens. We choose to pack all semantic tokens in protocols, so as to force any theme to manage them. Because Swift does not have notions of abstract classes compared to Kotlin, we have choosen to define an `OUDSTheme` which can be considered like an almost-abstract class.

Then, a white label theme may just inherit from this class and override the tokens it needs.
The real, default theme to use, will be the `OrangeTheme` providing in its module brand colors and overriding some tokens with the suitable values. In fact, because the `OUDSTheme` and the `OrangeTheme` are isolated, the `OUDSTheme` cannot get the Orange brand colors, so some tokens cannot be defined at that level but remain overridable in the subclass.

The object oriented paradigm implementation in Swift is a bit different that the one found with Java or Kotlin. For example we do not have abstract classes and Swift relies a lot in composition with protocols and extensions. Thus a theme can be composed using protocols containing as properties the semantics tokens. These tokens must also be overridable. Any default values and logic can be in a kind of fake abstract class named `OUDSTheme`. This theme will be then subclassed using OOP inheritance in the real default theme named `OrangeTheme`. Any other theme can be a subclass of `OrangeTheme` (e.g. country specific theme) or `OUDSTheme` (for white label).

Themes must be able to override semantic tokens and components tokens, and use its own raw tokens without sharing them to other themes. The existing raw tokens, shared between all themes, are not overridable because their definitions are frozen.

<img width="1098" alt="Themes chart" src="https://github.com/user-attachments/assets/cfe632ba-07f6-4a3e-97bb-6723accc4ca6">

# The tokens

Tokens can be seen as atomic elements (but not with the same definition as in atomic design like the [Orange Design System implementation](https://github.com/Orange-OpenSource/ods-ios/)).

## Component tokens

A "component token" can be defined so as to be used in components and make the glue with semantic tokens. They must be overridable by themes. For example, a component token "button background" can point to a "danger information color" semantic token, pointing finaly to a "red color" raw tokens with a "FF0000" String raw value.

## Semantic tokens

A *semantic token* points to a raw token, and is used by components. A semantic token brings meanings, higher level notions. For example, a raw token can be a "red color", and a semantic token pointing to it can be a "danger information color".
Semantic tokens are used by components tokens and shared definition of themes. They are splitted in kind of families, i.e. borders, dimensions, colors, spacings, elevations, sizings, opacities, grids and typographies. For some of theses tokens, like for borders, subfamilies can be defined likes width, radius and style. Finally, any of these raw tokens is associated to a raw value which will be - in the end - applied to SwiftUI views inside components. Type aliases will help to make a simple math between any semantic tokens and raw tokens.

<img width="2592" alt="Chart about semantic tokens" src="https://github.com/user-attachments/assets/3a000f60-07af-4388-ba7c-3ac384c436bf">

## Raw tokens

A *raw token* contains a raw value, like a dimension, a color, a size. We use here the smallest primitive type possible for several reasons. First, they will have a lower memory fingerprint (much better to save hunderds of hexadecimal strings compared to SwiftUI Color obbjects). In addition, because we splitted tokens in protocols / enums, and make implemention in extensions, and allow overriding, we are constrained to use @objc runtime which force us to use Objective-C compatible types. Having less code, not complex, will help the tokenator (the tool generated Swift source code from Figma JSON) to provide Swift sources in the near future.

To avoid to define data structures which can be heavy in the end like class or structs, only primitives types are used for raw tokens (thus indirectyl for higher level tokens like semantics and components ones). Use each time type aliases whill help develoeprs to find easily which type of tokens they want without using bigger objects.

<img width="2592" alt="Chart about semantic tokens" src="https://github.com/user-attachments/assets/42e0a78a-2e0d-4535-b510-dab4bcf76e72">

## Particular cases

There are some particular cases in the definition of tokens. In fact, the design team relies on *Figma* to define the design kits for all projects. These kits are based on tokens, i.e. kind of variables, any designer can user. However there are some specific needs for OUDS where notions are not available in *Figma*.

### The composite tokens

A *composite token* is a specific token which is defined by several tokens values.

#### In raw tokens

For example, `TypographyRawTokens` contain a token named `typeBold850`. This token is defined as is:

```swift
public static let typeBold850 = TypographyCompositeRawToken(size: fontSize850, lineHeight: fontLineHeight1050, weight: fontWeight700, letterSpacing: fontLetterSpacing850)
```

In fact, for the typography tokens, some raw tokens are composite because their definition rely on other tokens (here font size, font line height, font line weight, font letter spacing).

`ElevationRawTokens` contain also such composites tokens because some of these raw tokens are designed for box shadow effects, for example: 

```swift
public static let elevationBottom_1_100 = ElevationCompositeRawToken(x: elevationX0, y: elevationY100, blur: elevationBlur200, color: ColorRawTokens.colorTransparentBlack100)
```

Today `TypographyRawTokens` and `ElevationRawTokens` are the raw tokens types which contain composite tokens. There values are defined in dedicated files because the *tokenator* is not able to generate theme (the *Figma* tool does not handle composite tokens, so does not provide them in its JSON).

#### In semantic tokens

Because some raw tokens are composite which cannot be generated by the *tokenator*, the *semantic tokens* based on these particular *raw tokens* are defined beside the "common" semantic tokens.

Thus, all *elevation semantic tokens* not using composite raw tokens are declared in `ElevationSemanticTokens`, and composite tokens are declared in `ElevationCompositeSemanticTokens`. 

In addition, all *typography semantic tokens* not using composite raw tokens are declared in `TypographySemanticTokens`, and composite tokens are declared in `TypographyCompositeSemanticTokens`. 