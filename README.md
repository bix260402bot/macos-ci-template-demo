# macOS CI template demo

Tiny demo repo that shows two useful patterns for working with me on a macOS codebase:

1. A **real GitHub Actions macOS job** that runs tests for a Swift package.
2. An **Xcode app workflow template** that shows the shape for a real macOS app repo.

## Why this exists

From this Linux box, I can help write code, review code, refactor, and prepare CI, but I cannot truly validate a macOS app end to end without a macOS runner or a real Mac.

So the practical setup is:
- keep as much logic as possible in testable modules
- run those tests on GitHub Actions `macos-*` runners
- for full app validation, run `xcodebuild` in macOS CI

## What is in here

### 1) Real workflow: `.github/workflows/macos-swift-ci.yml`

This one should run green on GitHub because this repo includes a tiny Swift package with tests.

### 2) App template: `.github/workflows/macos-app-template.yml`

This is the shape I would usually set up for a real macOS app repo.
You would replace:
- `YourMacApp.xcodeproj`
- `YourMacApp`
- `YourMacAppTests`

with the actual project, scheme, and test target names.

## How we'd use this for your real app

- clone your app repo here
- inspect the Xcode project layout
- add a real macOS Actions workflow
- make the build/test commands concrete
- keep app logic testable so I can iterate faster

## Example `xcodebuild` commands

```bash
xcodebuild -project YourMacApp.xcodeproj \
  -scheme YourMacApp \
  -destination 'platform=macOS' \
  build

xcodebuild -project YourMacApp.xcodeproj \
  -scheme YourMacApp \
  -destination 'platform=macOS' \
  test
```
