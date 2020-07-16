## Strategies

### Run tests repeatedly until failure

`bin/dev/deflake-ui-tests.sh` 

will record test results in `test-results` folder.

### Run until first rare test event

`bin/dev/deflake-ui-tests.sh metrics`

will stop running successful tests if test run detected any rare test events.

## Most frequent causes

 * Unreliable Test API
   * clicking menu bar icon interaction while app is not front most and active
   * location services menu bar item displaces app icon
     * https://github.com/sparta-science/connect/issues/9
 * Unreliable API
   * launching app after update requires Launch Services to validate the app
     * https://github.com/sparta-science/connect/issues/7
     * https://github.com/sparta-science/connect/issues/11
   * moving app to /Applications takes time to complete multiple files copy. 
 * Interference from other apps or macOS
   * opened windows
     * Finder windows
   * system alerts
     * Are you sure you want to open this app?
     * App was downloaded from internet
 * Download time
   * https://github.com/sparta-science/connect/issues/10