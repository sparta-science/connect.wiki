UI Tests could become flaky

## Strategies

### Run tests repeatedly until failure

`bin/dev/deflake-ui-tests.sh` 

will record test results in `test-results` folder.

### Run until first rare test event

`bin/dev/deflake-ui-tests.sh metrics`

will stop running successful tests if test run detected any rare test events.