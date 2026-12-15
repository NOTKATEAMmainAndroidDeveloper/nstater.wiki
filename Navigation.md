Use the shared navigator to open routes from widgets and controllers.

### `N.navigation`

Attach the global navigator key once at the application root:

```dart
MaterialApp(
  navigatorKey: N.navigation.navigatorKey,
  home: const HomePage(),
);
```

Navigation is then available without a `BuildContext`:

```dart
final result = await N.navigation.to<String>(
  () => const DetailsPage(),
);

N.navigation.back('saved');

await N.navigation.off<void, void>(
  () => const LoginPage(),
  animation: NRouteAnimation.fade,
  duration: const Duration(milliseconds: 600),
);

await N.navigation.offAll<void>(
  () => const HomePage(),
  animation: NRouteAnimation.slideFromRight,
);
```

`to`, `off`, and `offAll` use `PageRouteBuilder`. The available presets are
`none`, `fade`, `fadeScale`, `scale`, `slideFromRight`, `slideFromLeft`,
`slideFromBottom`, and `slideFromTop`. `fade` is used by default.
Pass `duration` to override both the forward and reverse duration of any preset
for a particular navigation call.

Use `NRouteAnimation.custom` to compose fade, scale, and slide values:

```dart
await N.navigation.off<void, void>(
  () => const SplashScreen(),
  animation: const NRouteAnimation.custom(
    duration: Duration(milliseconds: 600),
    reverseDuration: Duration(milliseconds: 400),
    curve: Curves.easeOutCubic,
    reverseCurve: Curves.easeInCubic,
    opacityBegin: 0,
    scaleBegin: 0.92,
    offsetBegin: Offset(0, 0.08),
  ),
);
```

For complete control, pass a Flutter `RouteTransitionsBuilder`:

```dart
await N.navigation.to<void>(
  () => const DetailsPage(),
  animation: NRouteAnimation.custom(
    duration: const Duration(milliseconds: 500),
    transitionsBuilder: (_, animation, secondaryAnimation, child) {
      return RotationTransition(turns: animation, child: child);
    },
  ),
);
```

Named routes keep the transition configured by `MaterialApp`. Arbitrary Flutter
routes are supported as well:

```dart
await N.navigation.toNamed<void>('/profile', arguments: userId);
await N.navigation.offNamed<void, void>('/login');
await N.navigation.offAllNamed<void>('/home');

await N.navigation.toRoute<void>(
  PageRouteBuilder<void>(
    pageBuilder: (_, animation, secondaryAnimation) => const DetailsPage(),
  ),
);
```

`N.navigation.isReady` indicates whether the navigator has been mounted, and
`N.navigation.context` exposes its current context when integration with a
Flutter API requires one. Calling a navigation operation before attaching the
key throws a descriptive `StateError`.

For a nested navigator, attach the key returned by
`N.navigation.navigatorAdditionalKey('settings')` to its `Navigator`. Pass
`key: 'settings'` to navigation calls targeting that navigator.

### `N.context`

Attach the application context builder once at the application root:

```dart
MaterialApp(
  builder: N.contextBuilder,
  navigatorKey: N.navigation.navigatorKey,
  home: const HomePage(),
);
```

`N.context` is then available during the first build of route contents and can
read application-level inherited widgets such as `Localizations` and
`MediaQuery`. `N.isContextReady` reports whether that subtree is mounted. A
Flutter `BuildContext` cannot exist before `runApp` mounts the widget tree.

[Back to Home](https://github.com/NOTKATEAMmainAndroidDeveloper/nstater/wiki)
