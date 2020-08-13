## Strategies

### Run tests repeatedly until failure

`bin/dev/deflake-ui-tests.sh` 

will record test results in `test-results` folder.

### Run until first rare test event

`bin/dev/deflake-ui-tests.sh metrics`

will stop running successful tests if test run detected any rare test events.

Metrics are collected in this [Google Spreadsheet][1]

[1]:https://docs.google.com/spreadsheets/d/1_O2j2Ng1n5OEmTO8oK2q6Qd3-OYVJRkjsRUSu0Kv79I/edit?usp=sharing

## Most frequent causes

 * Unreliable Test API
   * clicking menu bar icon interaction while app is not front most and active
     * https://github.com/sparta-science/connect/issues/28
   * location services menu bar item displaces app icon
     * https://github.com/sparta-science/connect/issues/9
 * Unreliable API
   * launching app after update requires Launch Services to validate the app
     * https://github.com/sparta-science/connect/issues/7
     * https://github.com/sparta-science/connect/issues/11
     * https://github.com/sparta-science/connect/issues/17
     * https://github.com/sparta-science/connect/issues/40
   * moving app to /Applications takes time to complete multiple files copy. 
     * https://github.com/sparta-science/connect/issues/38
 * Interference from other apps or macOS
   * opened windows
     * Finder windows
   * system alerts
     * Computer name is already in use on the network
        * https://github.com/sparta-science/connect/issues/30
     * Are you sure you want to open this app?
        * https://github.com/sparta-science/connect/issues/13
     * Open for the first time
        * https://github.com/sparta-science/connect/issues/37
     * App was downloaded from internet
        * https://github.com/sparta-science/connect/issues/39
 * Download time
   * https://github.com/sparta-science/connect/issues/10
 * Libraries behavior changes depending on environment
   * https://github.com/sparta-science/connect/issues/12