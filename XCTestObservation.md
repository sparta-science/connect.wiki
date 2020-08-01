Xcode test framework XCTest provides [XCTestObservation](https://developer.apple.com/documentation/xctest/xctestobservation) protocol with callback to various test events.

Challenge is when to install test observation early enough to be called when tests start.

One solution is to use test bundle principal class, as described in https://stackoverflow.com/a/52300320

See [Principal.swift](https://github.com/sparta-science/connect/blob/a779563c2326e220b045802240ebb1a9c2bc4f15/UITests/Principal.swift#L3-L8):
```
class Principal: NSObject {
    override init() {
        super.init()
        RareEventMonitor.startMonitoring()
    }
}
```
which will launch our test observer: `RareEventMonitor`

Principal class is configured by `Info.plist` of the test bundle:

See [UITests/Info.plist](https://github.com/sparta-science/connect/blob/a779563c2326e220b045802240ebb1a9c2bc4f15/UITests/Info.plist#L21-L22)

```
	<key>NSPrincipalClass</key>
	<string>UITests.Principal</string>
```
