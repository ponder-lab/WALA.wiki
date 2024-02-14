1. Make required changes.
2. Build with Gradle in the root directory (for example):
    ```
    ./gradlew build -x test
    ```
    Unfortunately, Eclipse does not yet make the JAR files to be included in the build. Thus, this step is necessary.
3. Delete the WALA IDE feature from update site (long running UI bug in Eclipse).
4. Re-add the WALA IDE feature that ends in `.qualifier`.
5. Select"build.'
6. Commit and push all changes. The postfix `qualifier` will be replaced with a timestamp (similar to `SNAPSHOT` in Maven).
