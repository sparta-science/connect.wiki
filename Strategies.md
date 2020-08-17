# Decisions

To be questioned, reviewed, experimented with alternatives

## Tests
* Unit test coverage at 100% of the code
* Acceptance Tests coverage for 100% of features

## Continuous Integration

### GitHub Actions

* allow self-hosted runs
* community actions
* secrets

#### Self hosted

* Runs fast on dedicated Mac mini, because Xcode derived data is reused
* Run code on branches

#### Github hosted

* Run master to report state
* Run pull requests to validate merge from branches

## Dependencies

### Cocoapods

* stores local versions
   * fast to clone
   * no risk of losing access to sources
   * sources allow debugging into the library code

## Architecture
* Non-AppStore distribution
   * due to dynamically installing unsigned code
* Model-View-Controller-Service
   * most of the code should go to Services
* Storyboard based autolayout
   * minimal view code
* Protocol based Adapters for third party dependencies
   * test libraries setup
* Dependency Injection via property wrapper
   * allows loosely coupled code
   * enables independence from the third party
   * load dependencies on demand
   * wrap Apple singletons to swap for testing
* Catalina 10.15 and above deployment
   * [Combine](https://developer.apple.com/documentation/combine) event processing
* [Alamofire](https://github.com/Alamofire/Alamofire) publisher for downloads
* [Sparkle Updates](https://sparkle-project.org) to update app out of the AppStore

## Code Style
* [Apple guidelines](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/CodingGuidelines/CodingGuidelines.html)
* [SwiftLint](https://github.com/realm/SwiftLint)
   * autocorrect
* Tested code
   * [fail fast](https://www.martinfowler.com/ieeeSoftware/failFast.pdf)
   * force unwrap optionals on a never failing paths

## Targets
   * Testable - framework for most of the code
      * no dependencies
   * UnitSpecs - BDD style spec for Testable
      * fast
      * stable
      * 100% coverage
      * no network access
   * App - code that could not go to Testable
      * third party dependent code
      * contains app assets and resources
      * storyboard based autolayout
   * AppSpecs - BDD style spec for App target
      * loads main bundle as test host
      * test app configuration, dependencies
      * basic tests for storyboard
      * can access network for tiny downloads
   * UITest - recordable XCUIApplication tests
      * should pass within 10 minutes on CI
      * can access network for large downloads
      * scenario based, to avoid relaunching app for each test
      * independently executable tests

## Configurations

### Release
   * created by Archive, to skip `DEVELOPMENT_ASSET_PATHS = UnitSpecs`, see [project.pbxproj#L1361](https://github.com/sparta-science/connect/blob/346e67b4552b718dd6d437336aad38c2e01fb9ef/SpartaConnect.xcodeproj/project.pbxproj#L1361)
   * ignores Files with `Debug*` prefix, see [project.pbxproj#L1429](https://github.com/sparta-science/connect/blob/346e67b4552b718dd6d437336aad38c2e01fb9ef/SpartaConnect.xcodeproj/project.pbxproj#L1429)
   * hides environment selector by binding to [LoginController.hideEnvironments](https://github.com/sparta-science/connect/blob/04fb0ac50f3c966d71361a8791328647a987f4bc/Testable/LoginController.swift#L4) see [Main.storyboard#L819](https://github.com/sparta-science/connect/blob/346e67b4552b718dd6d437336aad38c2e01fb9ef/App/Base.lproj/Main.storyboard#L819)
### Debug
   * created by Run, Test
   * contains environments selector:
       * staging
       * local
       * simulated