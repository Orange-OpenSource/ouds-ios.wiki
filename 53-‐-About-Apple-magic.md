For newcomers on Apple development or contributors who want to define their own setup, here are some explainations about how things have been defined in OUDS iOS side.

# The Apple Team

We use an *Apple Team* named *France Telecom* with identifier *MG2LSJNJB6*. These information are public, you can find traces of them in the project Xcode settings.
You may need to join our team if you are an Orange subcontractor or employee, otherwise you will have to use another *Apple team*.

We do not use *InHouse* account because demo apps can be shipped outside the company, and that's an infringement. 
In addition *InHouse* is not compatible with MDM solution like Intunes which can be integrated in devices used for tests.
Thus we use classic account with the limit of 100 devices.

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

We defined an *app*, named *Design System Toolbox (Swift)*. There is another app named _Design Toolbox Flutter_ related to the OUDS [Flutter library](https://github.com/Orange-OpenSource/ouds-flutter).

# TestFlight

The *Apple app* is used mainly for *TestFlight*, no production app will be shipped from there.
This app is strongly related to an *App ID* used as *bundle identifier* in Xcode side: *com.orange.ouds.demoapp*.

Teams for external tests have been defined so as to send alpha, beta or pseudo-production builds: *alpha-team*, *beta-team* and *public-access*. Contact us if you want to join the party!

To manage apps, go to [appstoreconnect.apple.com](https://appstoreconnect.apple.com/).

# App ID

The [developer.apple.com](https://developer.apple.com/account/resources/identifiers/list) portal helps to manage identifiers like *App IDs*.
We set the capabilities and permissions for this identifier if needed.

In our case the current *App ID* (associated of course to our *Apple Team*) has for *Bundle ID* the value "com.orange.ouds.demoapp" and defines as platforms "iOS, iPadOS, macOS, tvOS, watchOS, visionOS".

*App IDs* and in the end *bundle identifiers* are related to the *Apple Team*.

# Certificates, devices and profiles

For *alpha* and *beta* builds, we use the *debug mode* of Xcode.
This mode defines the *signing strategy* to *automatically manage signing*. Thus, if developers want to compile the project, they will only need to be part of the *Apple Team*. If this feature is disabled, it will mean we will have to use each [*developer development certificate*](https://developer.apple.com/account/resources/certificates/list) to forge then a *mobile provisioning profile*. In the end, update the profile each time we onboard a new contributor. If people want to compile and are not part of our *team* they are still able to use their own.

For debug mode, automatic signing can suit your needs overall if you are several developers.
Otherwise you can create the provisioning profile with the *App ID* (category *iOS App Development*) and the *development certificate* of all contributors.

In few words with OUDS iOS, debug mode means no provisioning profile to define upstream.

For *production* builds, we use of course the Xcode release mode with the *automatically manage signing* feature disabled. Indeed we want to build the app for *AppStore* using a *mobile provisioning profile* with all the suitable configuration and signing certificates different to the debug mode.

For release mode, you will need profiles with *distribution certificate* and the *App ID* (category *App Store Connect*).

*Mobile provisioning profiles* are generated using a group of *certificates* for a specific *App ID* which defines the capabilities to use.
Beware, when you create your provisioning profile, do not choose a random name. Use the same name [as the one used in Fastfile to sign the app](https://github.com/Orange-OpenSource/ouds-ios-design-system-toolbox/blob/develop/DesignToolbox/fastlane/Fastfile#L465), i.e. "OUDS iOS app (release)".

*Certificates* are generated from the *Apple Team* (both *.cer* with only public key and *.p12* with public/private keys pair).
They precise if the *profile* is used for development (_Apple / iOS Development_) or for *App Store* (_Apple / iOS Distribution_).
A certificate is generated thanks to the *macOS* *Keychain* with a *Certificate Signing Request* (CSR).
If you want to put things in production beware, Apple limits you with three certifcates only for production.

To get the .p12 file, once you downloaded and installed the .cer file in your keychain, find the certificate and export it with the private key. You will then get a .p12 file.

Devices [must be registered](https://developer.apple.com/account/resources/devices/list) in the *Apple team* if we want to compile and debug on devices. We are limited here to 100 devices each year.

```mermaid
flowchart TD
%% Nodes
    A("Go to Apple Developer website (developer.apple.com)")
    B("Create if needed your developer account")
    C("Register your devices in your Team")
    D("If you don't have one, create an Apple Development certificate for you.
    You may need to ask for a Certificate Signing Request associated to your certificate creation request.
    You will then get the public key only file (.pub) or the file with public and private keys (.p12)")
    E("Download and install in your keychain your certificate")
    F("Create a new App ID with the good Apple team and the bundle identifier you want.
    No need to choose capabilities today for OUDS iOS")
    G("Create a new provisioning profile for iOS App Development using the App ID, your development certificate and the registered devices")
    H("Download and install in your keychain the provisioning profile")

%% Edge connections between nodes
    A --> B --> C --> D --> E --> F --> G --> H

%% Individual node styling.
    %% Purple
    style C color:#FFFFFF, fill:#AA00FF, stroke:#AA00FF

    %% Blue
    style D color:#FFFFFF, stroke:#2962FF, fill:#2962FF

    %% Green
    style F color:#FFFFFF, stroke:#00C853, fill:#00C853
    
    %% Red
    style G color:#FFFFFF, stroke:#FF1600, fill:#FF1600
```

# Bundle identifiers

The demo app *App ID* is *com.orange.ouds.demoapp*.
For debug mode, we defined in Xcode the *bundle identifier* to *com.orange.ouds.demoapp-debug*. It will prevent the debug app to override any existing installed apps with bundle identifier *com.orange.ouds.demoapp*.
For release mode, we define in Xcode the *bundle identifier* to *com.orange.ouds.demoapp*.

You can create any bundle identifiers you need and any developers certificates. The bundler identifier and the certificates will be used to forge the mobile provisioning profiles. You can use wildcards (*) if you are sure no capabilities or entitlements will be used but that's not the case for OUDS.

In few words: one *app*, one *App ID*, one "non-local" *bundle identifier*.

> [!CAUTION]
> Apple terms of uses must always be accepted, otherwise any TestFlight build and upload will fail.

# Fastlane for builds

[Fastlane](https://fastlane.tools/) helps us to automate things and is used in our CI/CD pipelines. It makes the alpha, beta and production builds and upload binaries to *TestFlight*.
It uses several environment variables which are defined in the *CI/CD* side (here internal GitLab).

# GiLab and settings

Some environment variables are:
- OUDS_APPLE_ISSUER_ID = Apple issuer identifier for TestFlight , unique to the *Apple Team*
- OUDS_APPLE_KEY_ID = *TestFlight* [integration API](https://appstoreconnect.apple.com/access/integrations/api) key identifier to send things to *TestFlight*
- OUDS_APPLE_KEY_CONTENT = *TestFlight* [integration API](https://appstoreconnect.apple.com/access/integrations/api) private key to send things to *TestFlight*
- OUDS_BUILD_CERTIFICATE_BASE64 = base 64 encoded content of P12 certificate (i.e. containing private key), distribution certificate, from which mobile provisioning profile is generated
- OUDS_BUILD_PROVISIONING_PROFILE_BASE64 = base 64 encoded content of mobile provisioning profile
- OUDS_P12_PASSWORD = password of the P12 file
- OUDS_DEVELOPER_BUNDLE_IDENTIFIER = *App ID* of the app to update
- OUDS_DEVELOPER_PORTAL_TEAM_ID = The *Apple Team* ID use for *TestFlight*, like _MG2LSJNJB6_
- OUDS_FASTLANE_APPLE_ID = The Apple identifier user for *Fastlane*, like the email address of the *Apple Team*
- OUDS_KEYCHAIN_PASSWORD = Some random password for keychain defined then destroyed in pipeline
- OUDS_UPLOAD_STORE_URL = URL of internal API to submit app to AppStore

---

> [!NOTE]
> There are several Apple team admins, and some of them are OUDS iOS maintainers. 
> Contact them using their Orange email address and yours.
> - Pierre-Yves Lapersonne
> - Ludovic Pinel
