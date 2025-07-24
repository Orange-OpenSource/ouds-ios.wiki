# Available themes

Today several themes are available:
- the [Orange theme](https://ios.unified-design-system.orange.com/documentation/oudsthemesorange/)
- the [Orange Business Tools theme](https://ios.unified-design-system.orange.com/documentation/oudsthemesorangebusinesstools/)
- the [Orange Inverse theme](https://ios.unified-design-system.orange.com/documentation/oudsthemesorangeinverse/)
- the [Sosh theme](https://ios.unified-design-system.orange.com/documentation/oudsthemessosh/)

They both are based on a kind of abstract theme ([OUDS Theme](https://ios.unified-design-system.orange.com/documentation/ouds/themes)).
You can get more details [about API availability here](https://github.com/Orange-OpenSource/ouds-ios/wiki/01-%E2%80%90-Available-API).

# The theme concept

A theme is, a fact, a big massive bucket of semantic tokens. We choose to pack all semantic tokens in protocols, so as to force any theme to manage them. Because Swift does not have notions of abstract classes compared to Kotlin, we have choosen to define an `OUDSTheme` which can be considered like an almost-abstract class.

Then, a white label theme may just inherit from this class and override the tokens it needs and must check in its side all tokens are defined (there are troubles with colors).
The real, default theme to use, will be the `OrangeTheme` providing in its module brand colors and overriding some tokens with the suitable values. In fact, because the `OUDSTheme` and the `OrangeTheme` are isolated, the `OUDSTheme` cannot get the Orange brand colors, so some tokens cannot be defined at that level but remain overridable in the subclass (see [this page for more details](https://github.com/Orange-OpenSource/ouds-ios/wiki/23-%E2%80%90-Figma-troubleshooting#non-isolation-between-tokens)).

The object oriented paradigm implementation in Swift is a bit different that the one found with Java or Kotlin. For example we do not have abstract classes and Swift relies a lot in composition with protocols and extensions. Thus a theme can be composed using protocols containing as properties the semantics tokens. These tokens must also be overridable. Any default values and logic can be in a kind of fake abstract class named `OUDSTheme`. This theme will be then subclassed using OOP inheritance in the real default theme named `OrangeTheme`. Any other theme can be a subclass of `OrangeTheme` (e.g. country specific theme) or `OUDSTheme` (for white label).

Themes must be able to override semantic tokens and components tokens, and use their own raw tokens without sharing them to other themes. The existing raw tokens, shared between all themes, are not overridable because their definitions are frozen.

Here is a chart about about theme are designed:

<img width="1908" height="1404" alt="OUDS - iOS - Chart - Themes classes diagram (v8)" src="https://github.com/user-attachments/assets/559f5098-f3b3-4ed6-800e-107b4aa89271" />

<a href="https://github.com/user-attachments/assets/559f5098-f3b3-4ed6-800e-107b4aa89271" title="Click to open the chart">
<img width="1836" alt="OUDS - iOS - Chart - Themes classes diagram (v8)" src="https://github.com/user-attachments/assets/559f5098-f3b3-4ed6-800e-107b4aa89271" />
</a>

Here is chart focused on `OrangeTheme`:

<a href="https://github.com/user-attachments/assets/42986005-daf2-49f7-813b-6fb44eb15116" title="Click to open the chart">
<img width="1476" alt="OUDS - iOS - Chart - Orange Theme (v1)" src="https://github.com/user-attachments/assets/42986005-daf2-49f7-813b-6fb44eb15116" />
</a>

Here is a chart explaining about a component through a theme can use tokens of components (and in the end raw tokens)

<a href="https://github.com/user-attachments/assets/a8a4b082-f289-482f-ada3-22f28e4dad1d" title="Click to open the chart">
<img width="882" alt="OUDS - iOS - Chart - Themes and components classes diagram (v1)" src="https://github.com/user-attachments/assets/a8a4b082-f289-482f-ada3-22f28e4dad1d" />
</a>

# Create a new theme

> [!NOTE]
> The creation of a theme implies to follow several steps in you want to add it to the OUDS iOS Swift Package.
> However is it still possible to define your own local theme by using for example subclasses of OrangeTheme and its providers
> or by defining your own providers, or by using existing providers from other themes.

## Structure and files

First, in the Swift package file, define the dedicated *library* and the associated *target* and if need *test target*.

Then apply the same architecture as the others themes, i.e.:
- *Declarations* folder containing declarations of *enum* for raw tokens
- *Providers* folder with declaration of tokens providers
- *Resources* for Icons (media folder) and Fonts ; it you use icons use the same name as the others
- *TypeAliases* folder with some type aliases for raw tokens for example
- *Values* folder with all the values of tokens for each tokens providers you defined above

Use inside these folders subfolders for component tokens, semantic tokens and raw tokens to keep things clear.

Define also the theme object with all the providers its needs, font registering methods and Bundle module defitions.

In the end add the documentation file.

## Tests

Add units tests to ensure your raw tokens did not changed. Add also unit tests to make controls on the type of your providers.
If your tokens have kind of relationships between them, test them.

## And also..

Format your sources, run the linter, and remove dead code.

## Need help?

You can have a look on the Orange theme definiton or Sosh theme definition.