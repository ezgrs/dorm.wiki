Welcome to the dorm wiki!


## Basic usage

Inside a Flutter project, add the dORM dependencies by running

```shell
dart pub add dorm_framework             # Includes the core application (language-agnostic)
dart pub add dorm_bloc_database         # Includes the engine to be used (implementation)
dart pub add dorm_annotations           # Includes annotations for you to generate dORM compatible code
dart pub add dorm_generator --dev       # Includes how the code will be generated based on the annotations
dart pub add build_runner --dev         # The code generator
dart pub add json_serializable --dev    # Make your models serializable
dart pub get
```

Create a *lib/models.dart* file with the following contents:

```dart
import 'package:dorm_framework/dorm_framework.dart';
import 'package:dorm_annotations/dorm_annotations.dart';

part 'models.g.dart';
part 'models.dorm.dart';

@Model(name: 'user', as: #users)
abstract class _User {
  @Field(name: 'name')
  String get name;

  @Field(name: 'birth-date')
  DateTime get birthDate;
}
```

That will be your schema. Generate the code based on it by running

```dart
dart run build_runner build
```

This will generate two files: *lib/models.dorm.dart* and *lib/models.g.dart*.

In your *lib/main.dart*, insert the following contents:

```dart
import 'package:dorm_framework/dorm_framework.dart';
import 'package:dorm_bloc_database/dorm_bloc_database.dart';

import 'models.dart';

// `$Dorm` is exported by models.dorm.dart, available through models.dart
// `Reference` is exported by dorm_bloc_database
class Dorm extends $Dorm<Reference> {
  const Dorm(super.engine);
}

void main() async {
  // `Engine` is exported by dorm_bloc_database
  final Engine engine = Engine();

  final Dorm dorm = Dorm(engine);

  print(await dorm.users.repository.peekAll());
  // Should evaluate to a empty list, since we have no models inside the database

  final User user = await dorm.users.repository.put(
    const UserDependency(),
    const UserData(name: 'Lee', birthDate: DateTime(2021, 6, 13)),
  );
  // Inserts this model into the database

  print(user.id);           // the unique ID for the created model, as string
  print(user.name);         // Lee
  print(user.birthDate);    // 2021-06-13T00:00:00

  print(await dorm.users.repository.peekAll());
  // Should evaluate to a list with a single User, the one we just built
}
```