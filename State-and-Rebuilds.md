Use reactive values for state that individual widgets observe.

### `NVar<T>`

Reactive value with subscribe / unsubscribe:

```dart
final n = NVar<int>(0);
n.addListener((v) => print('new value: $v'));
n.value = 42;
// new value: 42
print(n.value);
// 42
```

**Custom equality:**

```dart
final selection = NVar<({int id, String label})>(
  (id: 1, label: 'Inbox'),
  isEqual: (previous, next) => previous.id == next.id,
);
```

### `NField<T>`
A widget that listens to an `NVar` and rebuilds only when the value actually changes:

```dart
NField<int>(
  data: counter,
  builder: (v) => Text('$v'),
);
```

**Selective rebuilds:**

```dart
class User {
  final String name;
  final int age;
  User(this.name, this.age);
}

final userVar = NVar<User>(User('John', 30));

// Rebuild ONLY when name changes, ignore age updates
NField<User>(
  data: userVar,
  shouldRebuild: (prev, curr) => prev.name != curr.name,
  builder: (user) => Text(user.name),
);
```

### `NVarCombiner<R>`

Combine multiple `NVar` sources into a single computed value that automatically updates when any source changes:

```dart
final firstName = NVar<String>('John');
final lastName = NVar<String>('Doe');

// Combine two sources
final fullName = NVarCombiner(
  [firstName, lastName],
  () => '${firstName.value} ${lastName.value}',
);

print(fullName.value); // John Doe

firstName.value = 'Jane';
print(fullName.value); // Jane Doe
```

**Form validation example:**

```dart
final email = NVar<String>('');
final password = NVar<String>('');
final acceptTerms = NVar<bool>(false);

final isFormValid = NVarCombiner(
  [email, password, acceptTerms],
  () => email.value.contains('@') &&
      password.value.length >= 6 &&
      acceptTerms.value,
);

// Use in UI
NField<bool>(
  data: isFormValid,
  builder: (isValid) => ElevatedButton(
    onPressed: isValid ? _submit : null,
    child: Text('Submit'),
  ),
);
```

---

Dispose reactive values and combiners with their owner. Dispose a combiner before the source values it listens to.

[Back to Home](https://github.com/NOTKATEAMmainAndroidDeveloper/nstater/wiki)
