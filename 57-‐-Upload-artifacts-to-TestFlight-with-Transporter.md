Today the CI/CD pipeline in on GitHub with GitHub Actions workflows and shared runners.
In addition there is the[ GitLab CI pipeline, hosted internally on GitLab](https://github.com/Orange-OpenSource/ouds-ios/wiki/51-%E2%80%90-About-continuous-integration-and-delivery#about-cicd-with-gitlabci), which makes the builds of [the design system toolbox app](https://github.com/Orange-OpenSource/ouds-ios-design-system-toolbox).
The GitLab CI pipelines makes the builds and upload the artifacts to TestFlight.

However it is possible to have troubles ion proxys, runners or environment which makes impossible to upload the IPA to TestFlight: it that can [Transporter can be used](https://apps.apple.com/fr/app/transporter/id1450874784?mt=12).
Here are the steps to use it.

> [!CAUTION]
> Always prefer to use the internal GitLab CI/CD pipelines

> [!NOTE]
> We suppose here you got the IPA to upload somewhere somehow
> (e.g. locally or from GitLab CI pipelines)

