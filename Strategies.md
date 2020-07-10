# Decisions

To be questioned, reviewed, experimented with alternatives

## Continuous Integration

### GitHub Actions

* allow self hosted runs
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
   * no risk of loosing access to sources
   * sources allow debug into the library code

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