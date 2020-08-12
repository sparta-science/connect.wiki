Sometimes there is a need to include some resources only for development builds. For example, we want to enable manual testing of hard to reproduce scenarios or pre-fill login credentials. We can include fixtures and code that will simulate such scenarios within the app. 

### Debug only code
Usual way to do it in code is by surrounding it with `#if DEBUG` statements, like:

```
   #if DEBUG
        let env = processInfo.environment
        if let debugBackend = env["debug-backend"], !debugBackend.isEmpty {
            login.environment = debugBackend
        }
        login.username = env["debug-email"]
        login.password = env["debug-password"]
    #endif
```
see [LoginController.swift][1]

[1]: https://github.com/sparta-science/connect/blob/770181bc5b54c4f9cdf6dfc086db942dbeb9b0eb/Testable/LoginController.swift#L15-L22

### Debug only files
When whole file needs to be excluded from the release we can use file prefix. For example, we have 
[DebugFileServer.swift][2] which is only included in Debug build.

Xcode allows to exclude sources based on file names:
<img width="961" alt="Screen Shot 2020-08-11 at 9 24 29 PM" src="https://user-images.githubusercontent.com/59230/89975125-ce338f00-dc19-11ea-9e5c-061c24802ab2.png">

By setting `EXCLUDED_SOURCE_FILE_NAMES` for Release configuration to have `Debug*` we can exclude source files that start with Debug from the Release build.


[2]: https://github.com/sparta-science/connect/blob/ea26e49b63aa840af240d94755b50c85fe0a09ee/Testable/DebugFileServer.swift

### Debug only resources

To include some resources in Debug only builds we can set
`DEVELOPMENT_ASSET_PATHS = UnitSpecs`
This way any resource within UnitSpecs folder will be excluded from Release.

<img width="958" alt="Screen Shot 2020-08-11 at 9 35 05 PM" src="https://user-images.githubusercontent.com/59230/89975428-8d884580-dc1a-11ea-9e3e-2ac13ec7d354.png">

In the above example `successful-response-invalid-tar.json` and `successful-response-valid-archive.json` are used for developer testing only. Those files simulate different responses from our server without reaching out to the network. This enables manual testers to see what happens without expense of setting up some hard to reproduce scenarios.

