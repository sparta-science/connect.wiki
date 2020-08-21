Our Swift project is using several [Cocoapods](https://Cocoapods.org) libraries. Cocoapods dependency manager also needs periodic updates.

## Automatic dependency updates

What if we can use Continuous Integration (CI) to update dependencies periodically.

1. schedule once a week job
1. check for dependencies updates
1. create pull request when there updates

### Example

1. `bundle update` to update CocoaPods manager
2. `pod update` to update libraries

See: 