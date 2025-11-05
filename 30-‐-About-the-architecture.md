# The OUDS iOS Swift Package

## Architecture of products

The OUDS iOS library provides a library as a *Swift Package* so as to let users (i.e. developers) to integrate the library inside Xcode.
It is not planned (yet) to expose the library as *XCFramework* or *Pod* (which will be sunset with CocoaPods in the end).

The architecture of the project with the themes definition can be explained as bellow.

<a href="https://github.com/user-attachments/assets/3ac4ffca-5abf-4ddd-8285-4deb88d52067" title="Click to open the chart">
<img width="2016" alt="OUDS - iOS - Chart - General (v3)" src="https://github.com/user-attachments/assets/3ac4ffca-5abf-4ddd-8285-4deb88d52067" />
</a>

This package contains several "products" with their own responsibilities and hierarchy.

<a href="https://github.com/user-attachments/assets/f07f80a3-83b4-479b-9021-523bb06f5735" title="Click to open the chart">
<img width="1170" alt="OUDS - iOS - Chart - Package diagram (v5)" src="https://github.com/user-attachments/assets/f07f80a3-83b4-479b-9021-523bb06f5735" />
</a>

There are also "umbrellas products" merging some products in one object to let user only import one dependency.

<a href="https://github.com/user-attachments/assets/b64112ee-500e-46f6-999c-976f3788f215" title="Click to open the chart">
<img width="1728" alt="OUDS - iOS - Chart - Package diagram with umbrellas (v1)" src="https://github.com/user-attachments/assets/b64112ee-500e-46f6-999c-976f3788f215" />
</a>

## Products list

### OUDSThemesContract

The OUDSThemesContract library contains high level utilities and objects.
It contains also the `OUDSTheme`, which can be seen as an abstract theme, a contract, to implement for white label themes for example.

[Go to documentation](https://ios.unified-design-system.orange.com/documentation/oudsthemescontract/)

### OUDSModules

This library will contain in the future the modules exposed by the library, i.e. packs of components and features.

[Go to documentation](https://ios.unified-design-system.orange.com/documentation/oudsmodules)

### OUDSComponents

This library contains the components exposed by the OUDS package, i.e. buttons, switches, checkboxes, etc..

[Go to documentation](https://ios.unified-design-system.orange.com/documentation/oudscomponents)

### OUDSComponentsUIKit

This library contains some OUDS SwiftUI components but wrapped inside UIKit view controllers to be used inside UIKit apps. This is very experimental and help is appreciated.

### OUDSThemesOrange

This library exposes the Orange brand theme, as a default theme for subthemes. This is the Orange theme for Orange products. It can be derivated.

[Go to documentation](https://ios.unified-design-system.orange.com/documentation/oudsthemesorange)

### OUDSThemesOrangeBusinessTools

This Orange Business Tools theme is for some specific use cases where users have heavy UI with a lof of items and , in the end, where there are constraints of spaces and dimensions.

[Go to documentation](https://ios.unified-design-system.orange.com/documentation/oudsthemesorangebusinesstools)

### OUDSThemesSosh

This library exposes the Sosh brand theme for all Sosh products.

[Go to documentation](https://ios.unified-design-system.orange.com/documentation/oudsthemessosh)

### OUDSThemesWireframe

This library exposes the Wireframe theme, i.e. a theme for mockups and prototyping without the Orange-flavored brand.

[Go to documentation](https://ios.unified-design-system.orange.com/documentation/oudsthemeswireframe)

### OUDSTokensComponent

This library contains tokens for components if existing semantic tokens are not enough.

[Go to documentation](https://ios.unified-design-system.orange.com/documentation/oudstokenscomponent)

### OUDSTokensSemantic

This library contains all the semantic tokens, used by components pointing to raw tokens.

[Go to documentation](https://ios.unified-design-system.orange.com/documentation/oudstokenssemantic)

### OUDSTokensRaw

This library contains all the raw tokens, i.e raw values to apply on components through semantic tokens.

[Go to documentation](https://ios.unified-design-system.orange.com/documentation/oudstokensraw)

### OUDSFoundations

This library contains the foundations objects and utils

[Go to documentation](https://ios.unified-design-system.orange.com/documentation/oudsfoundations)

# The Design System Toolbox app

Today the project contains a demo application exposing the features provided by the library. This iOS app is [hosted in a side GitHub repository](https://github.com/Orange-OpenSource/ouds-ios-design-system-toolbox).

# Use of Swift protocols and extensions

If you look in the source code, you may find we use a lot of *Swift protocols* for semantic and components tokens and *Swift enums* for raw tokens.
In fact, we declare all semantic and component tokens in protocols, with one protocol by "family" of tokens. It permits several things: to gather all tokens in one object, to force any thing wanting to implement tokens to implement **all** tokens. In addition, because these protocols containing the declarations of tokens are not updated by the *tokenator* (which updates the definitions of tokens, i.e. their implementations), we can write any documentation we want in the same file and this documentation is prevented to be erased by *tokenator* updates.

Extensions are used for the same logic: raw tokens are declared in a documented enum, and all tokens are generated in an extension of that enum. *static let* is used [for optimization issues with namespaces](https://forums.swift.org/t/static-let-in-enum-vs-struct/36152).

The tokens are overridden thanks to `@objc open` combination so as to make possible to override these values in extensions declared in protocols (thanks to `@objc`) and from objects outside the module (thanks to `open`). Thus we can split values and responsabilities in different _Swift Package Manager targets_ and keep overriding and inheritance possible.

# Use of Swift classes

Swift classes are used for themes implementation because they allow overriding and inheritance. Thus we can define subthemes and children classes for tests, overriding tokens we want. It matches perfectly the needs of this design system: define themes, which can be overridden or not (use of *final* or *open* keywords), with the possibility to override tokens.
