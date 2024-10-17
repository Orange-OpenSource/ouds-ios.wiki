# About tests

We managed to implement a big bunch of tesst for our library

## Unit tests of raw tokens

Raw tokens can have their values updated. Thus it is not relevant to make assertions on their values in most of cases.
However, we can tests other things: their internal relationships. For example, for colors raw tokens, we assume for a group of colors they will be one-by-one lighter and lighter. For sizes, we assume one-by-one their values will be bigger and bigger. We can also check some rules defined in Figma, like 4x factor so as to be sure any values is a factor of 4.

In fact some raw tokens have values which must not be changed (like font weights), because a mapping is done on them ; in this type of cases we test the values.

## Unit tests of semantic tokens

With the same logic applied to raw tokens tests, it is not relevant to test the values of the semantic tokens which can change. However, because the key feature of the library is to define themes, by overriding the values with subthemes, wwe have to be sure any semantic token can be overriden, that is the reason we test this property.

## UI tests with screenshots

In a near future we will have unit tests fo the rendering og the components. Because we provide a library exposing a design system, we must be sure the rendering and look and feel of the components do not have any regressions. Thus we define unit tests making screen shots previews of components using tokens.

## Other unit tests

Of course, we implement unit tests for other objects used inside the library.