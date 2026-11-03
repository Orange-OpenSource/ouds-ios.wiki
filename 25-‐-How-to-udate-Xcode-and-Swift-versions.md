Need to update Xcode or Swift? Here is a curated list of things to do.

# Swift Package 

## Xcode

### GitHub Actions workflows

Some GitHub Actions workflows use GitHub runners with Xcode and need to be updated:
- .github/workflows/build-and-test.yml
- .github/workflows/build-documentation.yml

### AI agents files

Update the files dedicated to GitHub Copilot agent:
- .github/copilot-instructions.md

### Tutorials

The project provides tutorials for users, mentioning the Xcode version and sharing a sample project with Xcode:
- Update mentions of Xcode in `.tutorial` files
- Open, compile, update the tutorial Xcode projects with the new Xcode version

### Other files

Some files refer to Xcode version, update them:
- .github/DEVELOP.md
- README.md
- CHANGELOG, obviously

## Swift

### Swift Format

Update the `--swiftversion` value in the `.swiftformat` file

### Package.swift

Update the `swift-tools-version` value in the `Package.swift` file

### AI agents files

Update the files dedicated to GitHub Copilot agent:
- .github/copilot-instructions.md

### Other files

Some files refer to Swift version, update them:
- .github/DEVELOP.md
- CHANGELOG, obviously

## Commands to run

Be sure everything work as expected.

Build the GitHub Pages documentatin (without online push):
```shell
./generate-web-documentation..sh --libversion=DEBUG --nozip
```

Build and test the Swift Package:
```shell
swift build && swift test
```

Format, lint and check dead code:
```shell
bundle exec fastlane format && bundle exec fastlane lint && bundle exec fastlane check_dead_code
```

# Design System Toolbox

## Xcode

### GitHub Actions workflows

Some GitHub Actions workflows use GitHub runners with Xcode and need to be updated:
- .github/workflows/build-and-test.yml

### AI agents files

Update the files dedicated to GitHub Copilot agent:
- .github/copilot-instructions.md

### Other files

Some files refer to Xcode version, update them:
- .github/DEVELOP.md
- README.md
- CHANGELOG, obviously

## Swift

### Swift Format

Update the `--swiftversion` value in the `.swiftformat` file

### AI agents files

Update the files dedicated to GitHub Copilot agent:
- .github/copilot-instructions.md

### Other files

Some files refer to Swift version, update them:
- .github/DEVELOP.md
- CHANGELOG, obviously

## Commands to run

Be sure everything work as expected.

Format, lint and check dead code 
```shell
bundle exec fastlane format && bundle exec fastlane lint && bundle exec fastlane ios check_dead_code
```

Build the project:
```shell
bundle exec fastlane ios build_debug && bundle exec fastlane mac build_debug && bundle exec fastlane vision build_debug && bundle exec fastlane watch build_debug && bundle exec fastlane tv build_debug
```

Run the tests
```shell
bundle exec fastlane ios test_snapshots && bundle exec fastlane ios test_ui && bundle exec fastlane ios test_unit
```