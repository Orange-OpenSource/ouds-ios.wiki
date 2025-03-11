Workding keys follow a logic of patterns shared between platforms. These keys will be managed by a third-party tool which will download the assets with the string entries.
Here are the rules explaining how wording keys are defined.

# Fragments of key

The key must have several fragments named "where", "what", "type" and "suffix" (optinal).

## Where

Path to locate the key: **<featureName>_<screenName>_<area>**
- <featureName> can be: _app_, _component_, _moreApps_, _about_ or _common_ for keys used across multiple places. 
- <screenName> (optional) is the page where is located the key. Note: The deeper the key is located in the application, the more screens are in the path.
- <area> (optional) indicates the area in the screen

Note: If a key is common in a part of the app, provides the path to this part followed by "common". 
Example: *app_components_common*

## What

Description of the key which allows to differentiate several labels, buttons or texts in the same screen.

## Type

Type of the key. It can be: 
- button for strings in buttons or icon buttons
- label for few words of text (tab, menu, title)
- text for long texts
- etc.

## Suffix

Essentially used for accessibility. It can be:
- a11y for vocalized strings
- hint additional vocalized string
- etc.

# Some example

Details button in the accessibility screen of the app about:
- "app_about_accessibility" + "details" + "button"
- *app_about_accessibility_details_button*

Details button a11y in the accessibility screen of the app about:
- "app_about_accessibility" + "details" + "button" + "a11y"
- *app_about_accessibility_details_button_a11y*

List item « Vertical image first card »:
- "app_components_cards" + "verticalImageFirst" + "label"
- *app_components_cards_verticalImageFirst_label*

CGU menu in the about screen of the app:
- "app_about" + "cgu" + "label"
- *app_about_cgu_label*

Accessibility of icon button in top bar:
- "app_topBar" + "palette" + "button" + "a11y"
- *app_topBar_palette_button_a11y*