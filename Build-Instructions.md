The library makes use of the Gradle wrapper to provide a platform independet building environment.  

To generate the library JAR just run on a command line:
```sh
gradlew jar
```

For the Javadocs run:
```sh
gradlew javadoc
```

To run the tests:
```sh
gradlew test
```
on a connected device:
```sh
gradlew cAT
```

To run the tests with code coverage:
```sh
gradlew jT
```

To run the FindBugs analyzer:
```sh
gradlew fM
```

To run the Android lint:
```sh
gradlew lint
```

For additional commands please refer to the [Gradle Android Plugin User Guide][1].


[1]:http://tools.android.com/tech-docs/new-build-system/user-guide