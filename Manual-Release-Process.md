## Manual process 
### until we automate it to run on CI with tagged releases

1. Increment version numbers in Info.plist
   * `CFBundleShortVersionString` to `1.1` as it will be visible to users
   * `CFBundleVersion` to `1.1.13` as it will be checked by updater
2. Build on local machine
   * Compress into zip file
   * Rename file with version, such as `SpartaConnect1.1.zip`
3. Create GitHub Release
   * Add release notes
   * Upload zip archive
4. Add release to the `appcast.xml`
   * add new `<item>`
   * add release notes
   * add `enclosure` tag
     1. url to the new zip in Releases
     2. set `sparkle:shortVersionString="1.1"`
     3. set `sparkle:version="1.1.13"`
     4. set `length` to the zip file size
5. UpdateAppTest.swift
   * change expected `Version 1.1 (1.1.13)`
   * push changes to the GitHub
6. Lower version in Info.plist
   * so `testAutoUpgrade` can still pass by upgrade
   * `CFBundleVersion` to `1.1.12` as it will be checked by updater
