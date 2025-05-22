You can test some specific builds.

# TestFlight builds

The _alpha_ (i.e. on-demand manually-triggered builds), _beta_ (i.e. automated nightly builds) and _production_ (i.e. manually-triggered builds) are available on _TestFlight_.

You need to be added in the *TestFlight* dedicated group to get the builds you want (*alpha-team*, *beta-team* or *public-access*).

Only development team can trigger and manage such builds.

Of course, you will need an Apple device like an iPhone or an iPad, with [TestFlight installed on it](https://testflight.apple.com/).

Contact [Pierre-Yves Lapersonne](https://github.com/pylapp) or [Ludovic Pinel](https://github.com/ludovic35) to get access or to ask alpha builds on a specific GitHub branch.

# Local builds

## On simulator

You can also build locally on simulators. 
You will have to use a macOS–powered computer supporting at least **Xcode 16** (i.e. **macOS Sonoma 14.5** or later). 
Then the [suitable version of Xcode must be downloaded](https://xcodereleases.com/) (see the which one [in the README](https://github.com/Orange-OpenSource/ouds-ios)) with all the needed SDK (we support iOS 15 at least). 
After that, [download the source code of the demo app using GitHub](https://github.com/Orange-OpenSource/ouds-ios-design-system-toolbox/) (clone or direct download if you want). 
Open the *DesignToolbox.xcworkspace* file using Xcode (located in *DesignToolbox* folder), then build on a simulator.

## On device

If you want to build on your own devices, you have two solutions.

### Use the current setup

1. Create your [Apple developer account](https://developer.apple.com/) if you don't have one
2. Ask one of the Apple team admin to add you (see below)
3. Register your device in the team ([to be listed there](https://developer.apple.com/account/resources/devices/list))

You will be then able to build in *debug mode* on your device.

### Use your setup

1. Create your [Apple developer account](https://developer.apple.com/) if you don't have one
2. Have an Apple team
3. Assign your team as the *Team* section for the *signing and capabilities* section in Xcode project
4. Use your own bundle identifier
5. Enjoy the certificates process to have the mobile provisoning profiles

[More details here in the wiki](https://github.com/Orange-OpenSource/ouds-ios/wiki/53-%E2%80%90-About-Apple-magic).

