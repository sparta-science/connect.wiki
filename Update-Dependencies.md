Our Swift project is using several [Cocoapods](https://Cocoapods.org) libraries. Cocoapods dependency manager also needs periodic updates.

## Automatic dependency updates

What if we can use Continuous Integration (CI) to update dependencies periodically.

1. schedule once a week job
1. check for dependencies updates
1. create pull request when there updates

### Example

1. `bundle update` to update CocoaPods manager
2. `pod update` to update libraries

See weekly run: https://github.com/sparta-science/connect/runs/1011433979

Workflow:
https://github.com/sparta-science/connect/blob/master/.github/workflows/update-dependencies.yml#L28-L33
```
    - run: bundle update
    - run: pod update
    - name: Create Pull Request
      uses: peter-evans/create-pull-request@v3.1.2
      with:
        title: Update dependencies
```