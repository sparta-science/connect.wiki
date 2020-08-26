## Strategies

### Run tests repeatedly until failure

`bin/dev/deflake-ui-tests.sh` 

will record test results in `test-results` folder.

### Run until first rare test event

`bin/dev/deflake-ui-tests.sh events`

will stop running successful tests if the test run detected any rare test events.

Metrics are collected in this [Google Spreadsheet][1]

[1]:https://docs.google.com/spreadsheets/d/1_O2j2Ng1n5OEmTO8oK2q6Qd3-OYVJRkjsRUSu0Kv79I/edit?usp=sharing

### Measure frequency of rare test events

Periodic test repeated runs CI report test metrics and detect flaky tests. See [deflaking-on-github](https://github.com/sparta-science/connect/actions?query=workflow%3Adeflaking-on-github)

## Summary of rare test events


| host                     | Latest Timestamp    | runs | first time open alert | had to retry launching |
|--------------------------|---------------------|--------------------------------|------------------------------|-------------------------------|
| deflaking-on-github      | 08/25/2020 23:49:02 |                            469 |                           18 |                             1 |
| deflaking-on-self-hosted | 08/25/2020 23:49:00 |                            737 |                            0 |                             0 |
| on-github                | 08/24/2020 20:36:05 |                              6 |                            0 |                             0 |
| paul-dev-machine         | 08/24/2020 11:15:10 |                            257 |                            0 |                             0 |
| r2d2                     | 08/24/2020 09:14:14 |                            206 |                            0 |                             0 |
| self-hosted-test         | 08/24/2020 20:54:53 |                              8 |                            0 |                             0 |
| Grand Total              | 08/25/2020 23:49:02 |                           1683 |                           18 |                             1 |

Imported from the pivot table on hostname and event count. It shows that 

1. There are only 2 rare events
1. Most likely to happen on a slow virtual machine of Github runner.
2. **first time open alert** has ~4% chance
3. **retry launching** has ~0.2% chance

Which is now reflected in the rare event enum:

https://github.com/sparta-science/connect/blob/4925fcb7e0b4bb2e9fd5fada99af17134ffe4c68/UITests/RareEventMonitor.swift#L9-L12
```
enum RareEvent: String, CaseIterable {
    case firstTimeOpenAlert     // 4% chance on github runner, cause https://github.com/sparta-science/connect/issues/55
    case hadToRetryLaunching    // 0.3% chance on self-hosted or github, cause https://github.com/sparta-science/connect/issues/17
}
```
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
   * https://github.com/sparta-science/connect/issues/67
 * Libraries behavior changes depending on environment
   * https://github.com/sparta-science/connect/issues/12