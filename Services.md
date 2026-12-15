Register application-owned dependencies once and retrieve them by type or name.

Register and retrieve application-owned services without factories:

```dart
await N.services.register<ApiClient>(
  ApiClient(),
  dispose: (client) => client.close(),
);

await N.services.registerAsync<Database>(
  Database.open,
  dispose: (database) => database.close(),
);

final api = N.services.get<ApiClient>();
final database = await N.services.getAsync<Database>();
```

The combination of service type and optional `name` identifies a registration:

```dart
await N.services.register<ApiClient>(
  ProductionApiClient(),
  name: 'production',
);

final api = N.services.get<ApiClient>(name: 'production');
```

Registering the same type and name again is a normal replacement operation. The
old service is disposed, the new one is installed, and a replacement event is
emitted:

```dart
N.services.events.listen((event) {
  print('${event.type}: ${event.serviceType} (${event.name})');
});

await N.services.register<ApiClient>(newClient);
```

Services using the `NServiceMixin` mixin are marked with `isGlobal = true` when they
are registered. `NController` includes this contract automatically. Services
implementing `NDisposable` are also disposed automatically; other services can
provide a synchronous or asynchronous `dispose` callback. Registry events
contain only type and name metadata, and service instances are never written to
the diagnostic log.

```dart
final api = N.services.tryGet<ApiClient>();
final registered = N.services.isRegistered<ApiClient>();

await N.services.unregister<ApiClient>();
await N.services.reset();
```

During asynchronous replacement, synchronous `get<T>()` continues returning the
old ready service. `getAsync<T>()` waits for the pending replacement. If no old
instance exists yet, `get<T>()` throws a `StateError` with guidance to use
`getAsync<T>()`.

[Back to Home](https://github.com/NOTKATEAMmainAndroidDeveloper/nstater/wiki)
