
# Flutter Progress 📈
| Title | Description |
|--|--|
| Dart | 1️⃣ [Basic-1](https://github.com/sandeepdewangan/flutter/blob/main/docs/dart_basics1.md) 2️⃣ [Basic-1](https://github.com/sandeepdewangan/flutter/blob/main/docs/dart_basics2.md)|
| Riverpod | 1️⃣ [Basic](https://github.com/sandeepdewangan/flutter/blob/main/docs/riverpod1.md) 2️⃣ [Advanced](https://github.com/sandeepdewangan/flutter/blob/main/docs/adv_riverpod-1.md) 3️⃣ [Riverpod3 Code](https://github.com/sandeepdewangan/riverpod3)|
| Riverpod Apps | 1️⃣ [Todo Sync App](https://github.com/sandeepdewangan/riverpod_todo_sync) 2️⃣ [Todo Async App](https://github.com/sandeepdewangan/riverpod_todo_async) 3️⃣ [Weather Async App](https://github.com/sandeepdewangan/riverpod_weather_async) 4️⃣ [Weather App - Initial Location Selected](https://github.com/sandeepdewangan/riverpod_weather_initial_location) 5️⃣ [Firebase Auth App](https://github.com/sandeepdewangan/riverpod_firebase_auth) 📌 [Forked](https://github.com/sandeepdewangan/firebase_auth_riverpod) 6️⃣ Pagination App ⏳  7️⃣ [Go Router with Riverpod](https://github.com/sandeepdewangan/flutter/blob/main/docs/gorouter-riverpod.md)|
| Theme | 1️⃣ [Basic](https://github.com/sandeepdewangan/flutter/blob/main/docs/theme.md) |
| Animation| 1️⃣ [Basic](https://github.com/sandeepdewangan/basic_animation) |
| Testing| ⏳  |
| GoRouter | 1️⃣ [with Riverpod](https://github.com/sandeepdewangan/flutter/blob/main/docs/gorouter-riverpod.md) | 
| Responsive UI | ⏳ |
| FastAPI | ⏳ |


# Important Configuration
`analysis_options.yaml`
```xml
include: package:flutter_lints/flutter.yaml

# Always install the latest version
plugins:
  riverpod_lint: ^3.2.0

analyzer:
  errors:
    invalid_annotation_target: ignore
  exclude:
    - build/**
    - android/**
    - ios/**
    - web/**
    - windows/**
    - macos/**
    - linux/**
    - .dart_tool/**
    - lib/generated_plugin_registrant.dart
    - test/**.mocks.dart
    - "**/*.g.dart"
    - "**.config.dart"
    - "**/*.freezed.dart"

formatter:
  trailing_commas: preserve

linter:
  rules:
    avoid_print: false
    no_leading_underscores_for_local_identifiers: false
    omit_local_variable_types: false
    prefer_const_constructors: true
    prefer_const_constructors_in_immutables: true
    prefer_final_fields: true
    prefer_final_in_for_each: true
    prefer_relative_imports: true
    sort_constructors_first: true
    unawaited_futures: true
```
### Packages

| Package Name  | Description |
| ------------- | ------------- |
| Equatable | To use equatable with Data Class Generator, go to setting of data class generator and select "use equatable" |
| json_annotation & dev:json_serializable  | For models to create fromJson() |
| dev:build_runner  | Code generator Use: dart run build_runner build or watch |
| Either | When calling API from repository we can use either package. In business logic classes using try catch is not advised|

### VS Code Extensions
1. Dart
2. Flutter
3. Dart Data Class Generator by Ricardo Emerson
4. Flutter Riverpod Snippets by Robert Brunhage
5. Freezed by Blaxou
6. Image Preview by Kiss Tamás
7. DotENV by mkiestead
8. Error Lens by Alexander
9. YAML by Red Hat
10. Dart-import
11. Pubspec assist
12. vscode-icons
