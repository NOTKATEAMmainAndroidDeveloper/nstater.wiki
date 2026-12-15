Use a controller to own screen state and resources. `NState` ties the controller lifecycle to the widget tree.

### `NController`

Base controller class with subscriptions and no dependencies:

```dart
class CounterController extends NController<CounterController> {
  int count = 0;

  void increment() {
    count++;
    update(); // Notify all listeners
  }

  @override
  void onInit() {
    // Called before the first widget build
    print('Controller initialized');
    super.onInit();
  }

  @override
  void onReady() {
    // Called after the first frame
    print('Controller ready');
    super.onReady();
  }

  @override
  void dispose() {
    // Clean up resources
    print('Controller disposed');
    super.dispose();
  }
  
  @override
  void beforeMount() {
    // Called before onInit
    print('Controller before mount');
    super.beforeMount();
  }
}
```

#### Animation controllers

Use `NSingleTickerProviderMixin` when a controller owns one active
`AnimationController`:

```dart
class MenuController extends NController<MenuController>
    with NSingleTickerProviderMixin<MenuController> {
  late final AnimationController animation;

  @override
  void onInit() {
    animation = AnimationController(
      vsync: this,
      duration: const Duration(milliseconds: 300),
    );
    super.onInit();
  }

  @override
  void dispose() {
    animation.dispose();
    super.dispose();
  }
}
```

Use `NTickerProviderMixin` instead when the controller owns multiple active
animation controllers:

```dart
class PageController extends NController<PageController>
    with NTickerProviderMixin<PageController> {
  late final AnimationController header;
  late final AnimationController content;

  @override
  void onInit() {
    header = AnimationController(vsync: this);
    content = AnimationController(vsync: this);
    super.onInit();
  }

  @override
  void dispose() {
    header.dispose();
    content.dispose();
    super.dispose();
  }
}
```

Always dispose animation controllers before calling `super.dispose()`. The
mixins also clean up any remaining tickers defensively and automatically mute
them when the surrounding `TickerMode` is disabled.


### `NState<C extends NController<C>>`
Builds UI based on a controller and automatically creates and disposes it:

```dart
NState<CounterController>(
  create: () => CounterController(),
  builder: (controller) => Column(
    children: [
      Text('Count: ${controller.count}'),
      ElevatedButton(
        onPressed: controller.increment,
        child: Text('Increment'),
      ),
    ],
  ),
);
```

The controller is created once for the lifetime of the `NState` element. Use a
different widget key when a new controller instance is required.

`NState` can also use a controller owned by `N.services`:

```dart
NState<AuthController>(
  create: N.services.get<AuthController>,
  builder: (controller) => AccountScreen(controller: controller),
);
```

The registry sets `controller.isGlobal` to true. `NState` still subscribes and
runs its widget lifecycle callbacks, but it never disposes a global controller.
Only its external owner can destroy it through `N.services.unregister`, service
replacement, or `N.services.reset()`.

[Back to Home](https://github.com/NOTKATEAMmainAndroidDeveloper/nstater/wiki)
