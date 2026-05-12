# Cut a New Release

`ponder-lab/WALA` maintains one long-lived branch per WALA minor version (`v1.6`, `v1.7`, ...) whose `com.ibm.wala-repository/` directory holds a pre-built p2 update site. Eclipse-PDE consumers (e.g., `ponder-lab/Hybridize-Functions-Refactoring`) point at the raw GitHub URL of that directory on the appropriate branch.

When an Ariadne (`wala/ML`) release advances its WALA dependency to a new minor version, a new branch on `ponder-lab/WALA` must be cut carrying a fat-bundle p2 site for that WALA version.

## Automated Procedure (Recommended)

Use [`ponder-lab/WALA-release-tooling`](https://github.com/ponder-lab/WALA-release-tooling). The script there pulls the WALA framework jars from Maven Central, the Guava transitive dep, and the Eclipse-side shell classes from the previous-version fat bundle, then generates the OSGi manifest and runs Eclipse's p2 publisher.

```sh
git clone https://github.com/ponder-lab/WALA-release-tooling
cd WALA-release-tooling
export ECLIPSE_HOME=/path/to/eclipse
./build-fat-bundle.sh <wala-version>     # e.g., 1.7.1
```

Output lands in `./out/com.ibm.wala-repository/`. The script prints the suggested `git checkout`/`rsync`/`commit`/`push` sequence to commit the artifacts onto a new `v<major>.<minor>` branch on `ponder-lab/WALA`. See the tooling repo's README for prerequisites and details.

## Manual Procedure (Fallback)

If the automated tooling does not apply (e.g., the script needs an update for a structural WALA change), the historical Eclipse-based procedure is:

1. Make required changes.
1. Build with Gradle in the root directory (for example):
    ```
    ./gradlew build -x test
    ```
    Unfortunately, Eclipse does not yet make the JAR files to be included in the build. Thus, this step is necessary.
1. Delete the WALA IDE feature from update site (long running UI bug in Eclipse).
1. Re-add the WALA IDE feature that ends in `.qualifier`.
1. Select "build."
1. Commit and push all changes. The postfix `qualifier` will be replaced with a timestamp (similar to `SNAPSHOT` in Maven).
