[![pub.dev](https://img.shields.io/pub/v/nstater.svg)](https://pub.dev/packages/nstater)

**NStater brings typed reactive state and controller lifecycles to Flutter.** Start with a value and a widget that listens to it. Add a controller when a screen needs to own subscriptions, timers, or animations.

## Install

Requires Flutter **3.41.0+** and Dart **3.11.0+** within Dart 3.

```sh
flutter pub add nstater:^1.0.1
```

## Your first counter

Add `CounterView` to an existing Flutter app. `NState` owns the controller, `NVar` holds the count, and `NField` updates the number when the value changes.

```dart
import 'package:flutter/widgets.dart';
import 'package:nstater/nstater.dart';

class CounterController extends NController<CounterController> {
  final count = NVar(0);

  void increment() => count.value++;

  @override
  void dispose() {
    count.dispose();
    super.dispose();
  }
}

class CounterView extends StatelessWidget {
  const CounterView({super.key});

  @override
  Widget build(BuildContext context) {
    return NState<CounterController>(
      create: CounterController.new,
      builder: (controller) => Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          NField<int>(
            data: controller.count,
            builder: (count) => Text('$count'),
          ),
          GestureDetector(
            onTap: controller.increment,
            child: const Text('Increment'),
          ),
        ],
      ),
    );
  }
}
```

## Guides

- [State and rebuilds](https://github.com/NOTKATEAMmainAndroidDeveloper/nstater/wiki/State-and-Rebuilds) — Use reactive values for state that individual widgets observe.
- [Controllers and lifecycle](https://github.com/NOTKATEAMmainAndroidDeveloper/nstater/wiki/Controllers-and-Lifecycle) — Use a controller to own screen state and resources. `NState` ties the controller lifecycle to the widget tree.
- [Services](https://github.com/NOTKATEAMmainAndroidDeveloper/nstater/wiki/Services) — Register application-owned dependencies once and retrieve them by type or name.
- [Navigation](https://github.com/NOTKATEAMmainAndroidDeveloper/nstater/wiki/Navigation) — Use the shared navigator to open routes from widgets and controllers.
- [Migration to 1.x](https://github.com/NOTKATEAMmainAndroidDeveloper/nstater/wiki/Migration-to-1.x) — Update the SDK constraint and service mixin when moving from 0.x.

[API reference](https://pub.dev/documentation/nstater/latest/) · [Source and example](https://github.com/NOTKATEAMmainAndroidDeveloper/nstater)
