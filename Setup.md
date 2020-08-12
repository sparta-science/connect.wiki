## Developer Setup
* For Sparta Employees:
   * log into xcode account (⌘,) with Sparta Developer ID.
   * Import certificates from 1Password [Apple Developer ID Certificate][1]
* For non-Sparta Employees, set up your team-id in the local.xcconfig below

[1]: https://start.1password.com/open/i?a=OK5QGM6OR5E3HPW7RLEBXTPLGU&v=52ux64csoh3wzzgre5yye7ty2m&i=cf7xjmk765dmti6amxweuag2f4&h=sparta-science.1password.com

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

## Self Hosted Action Runner Setup

1. Setup account that will auto login
1. `brew install ruby`
2. [Setup GitHub Actions runner](https://github.com/sparta-science/connect/settings/actions)
3. [Start runner as a service](https://docs.github.com/en/actions/hosting-your-own-runners/configuring-the-self-hosted-runner-application-as-a-service)
4. Edit .env file to add:
    * `GEM_HOME=/Users/Sparta/.gem`
    * `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer`
5. Edit .path file to add paths to ruby and gems:
    * `/usr/local/opt/ruby/bin`
    * `/Users/Sparta/.gem/bin`
6. Test that after restarting the machine, runner comes online
