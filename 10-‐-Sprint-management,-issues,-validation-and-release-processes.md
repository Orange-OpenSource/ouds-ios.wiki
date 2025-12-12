# Working with sprints and board

## Sprints

We work with sprints of 3 weeks, which means we plan to make a new release each 3 weeks, in a kind of *Kanban* mode.
Each end of sprint implies internal meetings as *sprint demo*, *sprint review / retro* and *sprint grooming*.
Things shown at *sprint demo* should be done things or almost done, but it is possible to show some work in progress.

## Releases

This is the duty of the development team to define the versions of the releases (using [semantic versioning](https://semver.org/) and to say wether or not something can be shipped or not. We try until now to ship new release each end of sprint (i.e. 3 weeks). When we have a good idea of what will be shipped, i.e. near the end of the sprint, the development team can make [release candidate tags](https://github.com/Orange-OpenSource/ouds-ios/wiki/50-%E2%80%90-About-versions,-releases-and-builds).

The release consists of defining a GitHub release and an associated tag. The demo application is also shipped on the store. The dmeo application must reflect what provides the library.

## Issues and board

An issue clsoed you not have new comments furthermore if its associateds pull request has been merged.
If a bug occured after the merge and beta or prod release, another issue must be created.
If there are questions about the issue or discussions about how ti can be improved, a discussion must be opened in [ideas](https://github.com/Orange-OpenSource/ouds-ios/discussions/categories/ideas) or[Q/A](https://github.com/Orange-OpenSource/ouds-ios/discussions/categories/q-a).
In other words: do not flood or spam closed issues.

A [GitHub project](https://github.com/orgs/Orange-OpenSource/projects/40) exists at the organization level with also a focus on [the iOS project](https://github.com/orgs/Orange-OpenSource/projects/40/views/4).
In that board, you will find several columns:
- **No status** for issues without statuses, we did not check them yet
- **Triage** for issues to process in the future
- **Todo** for issues to process in the current sprint
- **In Progress** for issues the development team is working on
- **In Review** for issues for which impllementations has been made, reviewed, can be merged but need validation of product owner, accessibility referent and design team
- **Done** for any done and merge issues

### Definition of Ready (DoR)

We can define the *definition of ready* for issues as the following set of conditions:
- design for the demo app updated
- components, semantic, raw tokens available
- design of the component / module / feature ready

### Definition of Done (DoD)

We can define the *definition of done* for issues as the following set of conditions:
- demo app has been updated
- tokens (components, semantics, raws) updated
- component / feature / module implemented
- unit tests implemented
- UI tests implemented
- documentation updated (both Swift doc and DocC catalog)
- design team reviewed the evolution
- a11y expert reviewed the evolution
- PO reviewed the evolution
- Q/A team tested the evolution

This *definition of done* then relies strongly on alpha builds, and is also recalled in our [pull request template](https://github.com/Orange-OpenSource/ouds-ios/blob/develop/.github/pull_request_template.md)

### Use of issues / discussions labels

Issues must appear somewhere [in the board](https://github.com/orgs/Orange-OpenSource/projects/40/views/4).
Labels must be used to bring clarity, here are some you should use:
- [💥 blocking](https://github.com/Orange-OpenSource/ouds-ios/labels/%F0%9F%92%A5%20blocking) if the issue cannot be processed for some blocking reason
- [⚠ on hold](https://github.com/Orange-OpenSource/ouds-ios/labels/%E2%9A%A0%EF%B8%8F%20on%20hold) if the issue should not be processed yet because for example of a dependency
- [📱 demo app](https://github.com/Orange-OpenSource/ouds-ios/labels/%F0%9F%93%B1%20demo%20app) for any issue related to the demo app
- [🔍 triage](https://github.com/Orange-OpenSource/ouds-ios/labels/%F0%9F%94%8D%20triage) for issues not checked / read / managed yet, e.g. freshly-created issues
- [🔨 tool](https://github.com/Orange-OpenSource/ouds-ios/labels/%F0%9F%94%A8%20tool) for any issue related to tools, and they should not be reviewed by product owner, a11y team and design team
- [👌 OK PO](https://github.com/Orange-OpenSource/ouds-ios/labels/%F0%9F%91%8C%20OK%20PO) if the product owner validated the issue implementation
- [👌 OK Accessibility](https://github.com/Orange-OpenSource/ouds-ios/labels/%F0%9F%91%8C%20OK%20Accessibility) if the a11y team validated the issue implementation
- [👌 OK Design](https://github.com/Orange-OpenSource/ouds-ios/labels/%F0%9F%91%8C%20OK%20Design) if the design team validated the issue implementation
- [⌛ waiting for validations](https://github.com/Orange-OpenSource/ouds-ios/labels/%E2%8C%9B%20Waiting%20for%20validations) if a pull request has been reviewed by the development team and the associated issue (which should be in *in review* board column) must be validated by the product owner, the a11y team and the design team
- [⌛ waiting for code review](https://github.com/Orange-OpenSource/ouds-ios/issues?q=state%3Aopen%20label%3A%22%E2%8C%9B%20waiting%20for%20code%20review%22) if a pull request needs a review by developers
- [⌛ validations awaiting fixes](https://github.com/Orange-OpenSource/ouds-ios/issues?q=state%3Aopen%20label%3A%22%E2%8C%9B%20validations%20awaiting%20fixes%22) if validations made by PO, developers, a11y or design teams require fixes
- [👂 accessibility](https://github.com/Orange-OpenSource/ouds-ios/labels/%F0%9F%91%82%20acessibility) for issues related to accessibility
- [🐞bug](https://github.com/Orange-OpenSource/ouds-ios/labels/🐞%20bug) for issues related to bugs
- [📀 token](https://github.com/Orange-OpenSource/ouds-ios/labels/%F0%9F%93%80%20token) for any issue related to tokens
- [🆕 feature](https://github.com/Orange-OpenSource/ouds-ios/labels/%F0%9F%86%95%20feature) for new features
- [⚛ component](https://github.com/Orange-OpenSource/ouds-ios/labels/%E2%9A%9B%EF%B8%8F%20component) for issues related to components
- [🎇 module](https://github.com/Orange-OpenSource/ouds-ios/labels/%F0%9F%8E%87%20module) for issues related to modules
- [📘 library](https://github.com/Orange-OpenSource/ouds-ios/labels/%F0%9F%93%98%20library) for issues related to the Swift Package library and not the demo app
- [🖌 theme](https://github.com/Orange-OpenSource/ouds-ios/labels/%F0%9F%96%8C%EF%B8%8F%20theme) for issues related to themes
- [🌱 ecodesign](https://github.com/Orange-OpenSource/ouds-ios/labels/%F0%9F%8C%B1%20ecodesign) for ecodesign related topics
- [📖 documentation](https://github.com/Orange-OpenSource/ouds-ios/labels/%F0%9F%93%96%20documentation) for issues related to documentation
- [🍏 UIKit](https://github.com/Orange-OpenSource/ouds-ios/issues?q=state%3Aopen%20label%3A%22%F0%9F%8D%8F%20UIKit%22) for issues related to UIKit
- [#️⃣ REX and feebacks](https://github.com/Orange-OpenSource/ouds-ios/issues?q=state%3Aopen%20label%3A%22%23%EF%B8%8F%E2%83%A3%20REX%20and%20feebacks%22) for discussions and issues with feedbacks and suers turns of experience
- [🧑‍💻 Developer eXperience](https://github.com/Orange-OpenSource/ouds-ios/issues/labels?q=state%3Aopen%20label%3A%22%F0%9F%A7%91%E2%80%8D%F0%9F%92%BB%20Developer%20eXperience%22) for topics about developer experience and ease of use of the products for our users (developers etc.)
- [No specs ? No bugs !](https://github.com/Orange-OpenSource/ouds-ios/issues?q=state%3Aopen%20label%3A%22No%20specs%20%3F%20No%20bugs%20!%22) if an issue is created for a bug non-compliant things but specifications are missing or inaccurate
- [🧘 sprint break](https://github.com/Orange-OpenSource/ouds-ios/issues?q=state%3Aopen%20label%3A%22%F0%9F%A7%98%20sprint%20break%22) for topics to work on during quiet moments or sprint breaks

There are also labels for [CarPlay](https://github.com/Orange-OpenSource/ouds-ios/issues?q=state%3Aopen%20label%3ACarPlay), [iOS](https://github.com/Orange-OpenSource/ouds-ios/issues?q=state%3Aopen%20label%3AiOS), [iPadOS](https://github.com/Orange-OpenSource/ouds-ios/issues?q=state%3Aopen%20label%3AiPadOS), [macOS](https://github.com/Orange-OpenSource/ouds-ios/issues?q=state%3Aopen%20label%3AmacOS), [tvOS](https://github.com/Orange-OpenSource/ouds-ios/issues?q=state%3Aopen%20label%3AtvOS), [watchOS](https://github.com/Orange-OpenSource/ouds-ios/issues?q=state%3Aopen%20label%3AwatchOS), [visionOS](https://github.com/Orange-OpenSource/ouds-ios/issues?q=state%3Aopen%20label%3AvisionOS)

> [!NOTE]
> Here are the main labels, [find here the curated list](https://github.com/Orange-OpenSource/ouds-ios/labels)

# Use of pull requests

Each issue must have an associated pull request.
The issue is "shared" with people who created it, bug reporter, product owner, design and a11y teams etc. They are more apropriate for discussions and notifications than pull requests.
The pull request is dedicated to the development team ; expect no interaction from there is you are not part of the develoment team.
A pull request which must not be merged as is and is not ready to be reviewed must be in *draft mode*.
If a pull request has been reviewed, can be merged as is, but needs validation of product owner, design and a11y teams, a label "[⌛ Waiting for validations](https://github.com/Orange-OpenSource/ouds-ios/labels/%E2%8C%9B%20Waiting%20for%20validations)" is added on it.
If development team waits to much time for validation, it can decide to merge as is to prevent stale branches and massive rebases. Associated issues are closed, and for next improvements new issues must be created (and also if relevnt linked to older ones).

# Validation process

Here is a *Mermaid* chart explaining how validation is done

```mermaid
flowchart TD
%% Nodes
    P("In purple, tasks for develoment team")
    Q("In blue, tasks for PO / a11y / design teams")
    R("In green, automated or CI/CD tasks")

%% Individual node styling.
    %% Purple - for development team actions
    style P color:#FFFFFF, fill:#AA00FF, stroke:#AA00FF

    %% Blue for PO, a11Y and design team
    style Q color:#FFFFFF, stroke:#2962FF, fill:#2962FF

    %% Green for automated tasks or CI/CD related topics
    style R color:#FFFFFF, stroke:#00C853, fill:#00C853
```

```mermaid
flowchart TD
%% Nodes
    A("An issue is created")
    B("The development team moves the issue in 'In progress'")
    C("A draft pull request can be done")
    D("Implementation of the issue")
    E("Implemention done, pull request not anymore in draft mode")
    F("The development team makes code reviews")
    G{"Code review is OK ?"}
    H("Move issue in 'In review', mark pull request as 'Waiting for validations'")
    I("Make alpha build")
    J("Issue updated with build details")
    K{Request 3 reviews}
    L("Merge in develop branch")
    M("Nightly build (beta) with TestFlight and CI tags")
    N("Few days before end of sprint make release candidate tag")
    O("End of sprint, make new release, new tag, update issues with release details")

%% Edge connections between nodes
    A --> B --> C --> D --> E --> F --> G
    G -- NO --> D
    G -- YES --> H
    H --> I --> J --> K
    K -- OK PO --> L
    K -- OK accessibility --> L
    K -- OK design --> L
    L --> M --> N --> O

%% Individual node styling.
    %% Purple - for development team actions
    style B color:#FFFFFF, fill:#AA00FF, stroke:#AA00FF
    style C color:#FFFFFF, fill:#AA00FF, stroke:#AA00FF
    style D color:#FFFFFF, fill:#AA00FF, stroke:#AA00FF
    style E color:#FFFFFF, fill:#AA00FF, stroke:#AA00FF
    style F color:#FFFFFF, fill:#AA00FF, stroke:#AA00FF
    style G color:#FFFFFF, fill:#AA00FF, stroke:#AA00FF
    style H color:#FFFFFF, fill:#AA00FF, stroke:#AA00FF
    style I color:#FFFFFF, fill:#AA00FF, stroke:#AA00FF
    style J color:#FFFFFF, fill:#AA00FF, stroke:#AA00FF
    style L color:#FFFFFF, fill:#AA00FF, stroke:#AA00FF
    style M color:#FFFFFF, fill:#AA00FF, stroke:#AA00FF
    style N color:#FFFFFF, fill:#AA00FF, stroke:#AA00FF
    style O color:#FFFFFF, fill:#AA00FF, stroke:#AA00FF

    %% Blue for PO, a11Y and design team
    style K color:#FFFFFF, stroke:#2962FF, fill:#2962FF

    %% Green for automated tasks or CI/CD related topics
    style I color:#FFFFFF, stroke:#00C853, fill:#00C853
    style J color:#FFFFFF, stroke:#00C853, fill:#00C853
    style M color:#FFFFFF, stroke:#00C853, fill:#00C853
```