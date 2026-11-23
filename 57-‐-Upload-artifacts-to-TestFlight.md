# Context

Today the CI/CD pipeline in on GitHub with GitHub Actions workflows and shared runners.
In addition there is the[ GitLab CI pipeline, hosted internally on GitLab](https://github.com/Orange-OpenSource/ouds-ios/wiki/51-%E2%80%90-About-continuous-integration-and-delivery#about-cicd-with-gitlabci), which makes the builds of [the design system toolbox app](https://github.com/Orange-OpenSource/ouds-ios-design-system-toolbox).
The GitLab CI pipelines makes the builds and upload the artifacts to TestFlight.

However it is possible to have troubles on proxies, runners or environment which makes impossible to upload the IPA to TestFlight: in that can [Transporter can be used](https://apps.apple.com/fr/app/transporter/id1450874784?mt=12).
Here are the steps to use it.

> [!CAUTION]
> Always prefer to use the internal GitLab CI/CD pipelines

> [!NOTE]
> We suppose here you got the IPA to upload somewhere somehow
> (e.g. locally or from GitLab CI pipelines)

# Use GitLab CI

For alpha builds, go to `Pipeline > New Pipeline` in the iOS app distribution project.
Add the branch to build, and the issues to notify, or instead "-" if no issue.
Then click on "New pipeline" button, and run the build-alpha step.

For beta builds, just wait for the nightly or go to `Pipeline schedule` in the iOS app distribution project.
Then click on "play" button for the _Nightly build (beta version)_ schedule. It will trigger a new run.

For stable builds, go to `Pipeline > New Pipeline` in the iOS app distribution project.
Then click on "New pipeline" button, and run the build-stable step.

# Or instead use Apple Transporter

## 1. Download Apple Transporter

Get the Apple Transporter, [from official source like App Store](https://apps.apple.com/fr/app/transporter/id1450874784).
Connect your Apple developer account to it (the same Apple account you use for TestFlight management).

## 2. Identify the IPA file

From the artifacts you got after run of build steps, find the IPA file: it is the app to upload to TestFlight, signed with the suitable certificates.

<img width="345" height="191" alt="Finder listing artefacts" src="https://github.com/user-attachments/assets/c699a348-46c4-49b4-8349-d8b191d9724a" />

## 3. Add the app

Click on the big blue button, and select the IPA file.

<img width="952" height="756" alt="Screenshot of Transporter asking for IPA selection" src="https://github.com/user-attachments/assets/c61a8a08-c2bd-45fe-bbe9-cb98cbb0a639" />

## 4. Distribute the app to TestFlight

Then click on the "distribute" big blue button.
You then will see the status of the upload and processing by TestFlight.

<img width="952" height="756" alt="Screenshot of Transporter with upload details" src="https://github.com/user-attachments/assets/04d87c9c-f970-4ddf-9985-bc4ce9ad4c95" />

# Finish upload by associating the build to a test team

You will see the upload freshly added to TestFlight. You can check the version and build numbers.
When the process is done, add the build to the test team.

<img width="1147" height="187" alt="Builds list" src="https://github.com/user-attachments/assets/2825f22f-20aa-45d2-b9b3-cbaa402e3833" />

<img width="313" height="546" alt="Testing groups" src="https://github.com/user-attachments/assets/b6dd93f5-cd8b-4e95-9522-b535f10dc64e" />

> [!TIP]
> There is 1 internal test group for OUDS, dedicated to developers, with automatic uploads of builds

> [!TIP]
> There are 3 external test groups for OUDS:
> - alpha-team: for alpha builds, with Q/A, a11Y and design teams inside
> - beta-team: for nightly build (i.e. beta builds), with core team inside
> - public-access: for some users who want or need to have previews of OUDS without waiting for App Store release (i.e. share to theme some nightly builds)