# Singletons are bad

1. [Are Singletons Bad](https://cocoacasts.com/are-singletons-bad)
2. [Substituting Singletons With Dependency Injection](https://cocoacasts.com/nuts-and-bolts-of-dependency-injection-in-swift)

## Cocoa singletons

> The Cocoa frameworks often refer to a shared object or a shared instance. Take a look at these examples. URLSession and UserDefaults are both defined in the Foundation framework.

### Shared Defaults Object

```
        URLSession.shared
            .dataTaskPublisher(for: loginRequest(login, clientId: clientId))
            .map { $0.data }
            .decode(type: HTTPLoginResponse.self, decoder: JSONDecoder())
            .tryMap(transform(response:))
```
See [URLSession.shared examples][1]

[1]: https://github.com/sparta-science/connect/search?q=URLSession.shared&unscoped_q=URLSession.shared

The shared session could be used to load data from `file://` URL in tests.

### Shared Defaults Object

`UserDefaults.standard` is hard to use in tests as it loads states and even `UserDefaults()` loads the same state.

## Application Singletons

All use dependency injection to enable testability, loose coupling, and deferred instantiation.

## Dependency Injection

See [[Strategies#architecture]]. 