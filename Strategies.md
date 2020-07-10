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
   * created by Archive, to skip `DEVELOPMENT_ASSET_PATHS = UnitSpecs`
   * ignores Files with `Debug*` prefix
### Debug
   * created by Run, Test
   * contains environments:
       * staging
       * local
       * simulated