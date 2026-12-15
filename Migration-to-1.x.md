Update the SDK constraint and service mixin when moving from 0.x.

1. Use Flutter 3.41.0 or later and Dart 3.11.0 or later within Dart 3.
2. Replace `NService` with `NServiceMixin` in service mixin declarations.
3. Update the package constraint and run the analyzer.

```sh
flutter pub add nstater:^1.0.1
flutter analyze
```

See the [changelog](https://pub.dev/packages/nstater/changelog) for details.

[Back to Home](https://github.com/NOTKATEAMmainAndroidDeveloper/nstater/wiki)
