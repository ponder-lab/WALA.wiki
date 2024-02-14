1. Make required changes.
1. Build with Gradle in the root directory (for example):
    ```
    ./gradlew build -x test
    ```
    Unfortunately, Eclipse does not yet make the JAR files to be included in the build. Thus, this step is necessary.
1. Delete the WALA IDE feature from update site (long running UI bug in Eclipse).
1. Re-add the WALA IDE feature that ends in `.qualifier`.
1. Select"build.'
1. Commit and push all changes. The postfix `qualifier` will be replaced with a timestamp (similar to `SNAPSHOT` in Maven).
