For newcomers on Apple development or contributors who want to define their own setup, here are some explainations about how things have been defined in OUDS iOS side.

# The Apple Team

We use an *Apple Team* named *France Telecom* with identifier *MG2LSJNJB6*. These informations are public, you can find traces of them in the project Xcode settings.
You may need to join our team if you are an Orange subcontractor or employee, otherwise you will have to use another *Apple team*.

We do not use *InHouse* account because demo apps can be shipped outside the company, and that's an infringement. Thus we use classic account with the limit of 100 devices.

Want to manage that? Go to [developer.apple.com](https://developer.apple.com/account).

<!-- Rappel utile -->
<!--
- B9YP84K776 = compte Orange Innovation Cup "Orange Services SRL" géré par Violeta Istrate (iosapps.orangeprimezone@gmail.co) au 23/01/2025
- MG2LSJNJB6 = compte "France Telecom" de Lannion géré par Julien Galhaut (julien1.galhaut@orange.com) au 23/01/2025
- compte Orange entreprise = compte InHouse plus trop utilisable à cause de la solution de MDM Microsoft
- compte Orange stores = géré par OMA
- compte individuel @orange.com à ajouter au bon "compte Apple"
-->

# The Design System Toolbox app

We defined an *app*, named *Design System Toolbox (Swift)*. These are other apps named _Design Toolbox Flutter *_ related to the OUDS [Flutter library](https://github.com/Orange-OpenSource/ouds-flutter).

# TestFlight

The *Apple app* is used only for *TestFLight*, no production app will be shipped from there.
This app is strongly related to an *App ID* used as *bundle identifier* in Xcode side: *com.orange.ouds.demoapp*.

Teams for external tests have been defined so as to send alpha, beta or pseudo-production builds: *alpha-team*, *beta-team* and *public-access*. Contact us if you want to join the party!

To manage apps, go to [appstoreconnect.apple.com](https://appstoreconnect.apple.com/).

# App ID

The [developer.apple.com](https://developer.apple.com/account/resources/identifiers/list) portal helps to manage identifiers like *App IDs*.
We set the capabilities and permissions for this identifier if needed.

*App IDs* and in the end *bundle identifiers* are related to the *Apple Team*.

# Certificates, devices and profiles

For *alpha* and *beta* builds, we use the *debug mode* of Xcode.
This mode defines the *signing strategy* to *automatically manage signing*. Thus, if developers want to compile the project, they will only need to be part of the *Apple Team*. If this feature is disabled, it will mean we will have to use each [*developer development certificate*](https://developer.apple.com/account/resources/certificates/list) to forge then a *mobile provisioning profile*. In the end, update the profile each time we onboard a new contributor.

For *production* builds, we use of course the Xcode release mode with the *automatically manage signing* feature disabled. Indeed we want to build the app for *AppStore* using a *mobile provisioning profile* with all the suitable configuration and signing certificates different to the debug mode.

*Mobile provisioning profiles* are generated using a group of *certificates* for a specific *App ID* which defines the capabilities to use.

*Certificates* are generated from the *Apple Team* (both *.cer* with only public key and *.p12* with public/private keys pair).
They precise if the *profile* is used for development (_Apple / iOS Development_) or for *App Store* (_Apple / iOS Distribution_).
A certificate is generated thanks to the *macOS* *Keychain* with a *Certificate Signing Request* (CSR).

Devices [must be registered](https://developer.apple.com/account/resources/devices/list) in the *Apple team* if we want to compile and debug on devices. We are limited here to 100 devices each year.

# Bundle identifiers

The demo app *App ID* is *com.orange.ouds.demoapp*.
For debug mode, we defined in Xcode the *bundle identifier* to *com.orange.ouds.demoapp-debug*. It will prevent the debug app to override any existing installed apps with bundle identifier *com.orange.ouds.demoapp*.
For release mode, we define in Xcode the *bundle identifier* to *com.orange.ouds.demoapp*.

In few words: one *app*, one *App ID*, one "nno-local" *bundle identifier*.

# Fastlane for builds

[Fastlane](https://fastlane.tools/) helps us to automate things and is used in our CI/CD pipelines. It makes the alpha, beta and production builds and upload binaries to *TestFlight*.
It uses several environment variables which are defined in the *CI/CD* side (here internal GitLab).

# GiLab and settings

Some environment variables are:
- OUDS_APPLE_ISSUER_ID = Apple issuer identifier for TestFlight , unique to the *Apple Team*
- OUDS_APPLE_KEY_ID = *TestFlight* [integration API](https://appstoreconnect.apple.com/access/integrations/api) key identifier to send things to *TestFlight*
- OUDS_APPLE_KEY_CONTENT = *TestFlight* [integration API](https://appstoreconnect.apple.com/access/integrations/api) private key to send things to *TestFlight*
- OUDS_DEVELOPER_BUNDLE_IDENTIFIER = *App ID* of the app to update
- OUDS_DEVELOPER_PORTAL_TEAM_ID = The *Apple Team* ID use for *TestGlight*, like MG2LSJNJB6
- OUDS_FASTLANE_APPLE_ID = The Apple identifier user for Fastlane, like the email address of the *Apple Team*