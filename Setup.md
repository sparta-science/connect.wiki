## Developer Setup
* For Sparta Employees, log into xcode account (⌘,) with Sparta Developer ID.
* For non-Sparta Employees, set up your team-id in the local.xcconfig below

### Environment

Copy sample values to local files:
```
cp .envrc.sample .envrc
cp team.xcconfig local.xcconfig
```

Customize local environment:
* TeamID to build the app
* credentials for testing on staging
* URL where to submit metrics

### Tools

* https://direnv.net `brew install direnv`
* https://bundler.io `bundle`