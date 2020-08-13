### Prepare Pre-Release 
1. Increment version numbers in Info.plist
   * `CFBundleShortVersionString` to `1.1` as it will be visible to users
   * `CFBundleVersion` to `1.1.13` as it will be checked by updater
2. Commit the changes to Info.plist
3. Create a version tag
   * e.g. v1.52.76, push with `git push --tags`
   * wait for GitHub to create draft release
   * verify release, it should have
      * `archive.zip` with Debug symbols
      * `SpartaConnect.zip` notarized release app
      * **important** - link to the zip should be always the same: https://github.com/sparta-science/connect/releases/latest/download/SpartaConnect.zip
4. Add release to the `appcast.xml`
   * Take current appcast from latest release.
   * add new `<item>`
   * add release notes
   * add `enclosure` tag
     1. new url to SpartaConnect.zip should match the same format as the previous url
        * `url="https://github.com/sparta-science/connect/releases/download/v0.9.6/SpartaConnect.zip"`
     2. set `sparkle:shortVersionString="0.9.6"`
     3. set `sparkle:version="0.9.6"`
     4. set `length` to the zip file size (Total # of bytes)
   * Upload updated `appcast.xml` to the Pre-Release by editing the release
   
5. Publish draft as a pre-release
   * This will link the tag with the release

### Test Pre-Release and Promote it to Release
   1. Manually Test the app
      * Download the application from the release
      * Do a scan
   2. Promoting Release will allow existing version to update

### Test Update using automated UI Tests
5. UpdateAppTest.swift
   * change expected `Version 1.1 (1.1.13)`
   * push changes to the GitHub
6. Lower version in Info.plist
   * so `testAutoUpgrade` can still pass by upgrade
   * `CFBundleVersion` to `1.1.12` as it will be checked by updater
