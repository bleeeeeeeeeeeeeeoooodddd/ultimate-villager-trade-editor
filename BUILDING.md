# Building from source

Requirements: **Java 21** (Temurin or any JDK 21) and Gradle **8.13** (as pinned in
`gradle/wrapper/gradle-wrapper.properties`).

## One-time note about the Gradle wrapper jar

The repository intentionally does not carry `gradle/wrapper/gradle-wrapper.jar`
(it was published through an API that only accepts text files, and binary blobs
were excluded to keep the import faithful to the release sources). Regenerate it
once - either command works:

```bash
# If you have any Gradle >= 8.0 installed:
gradle wrapper --gradle-version 8.13

# Or let the build use a local Gradle 8.13 directly:
gradle build
```

Afterwards `./gradlew` works as usual:

```bash
./gradlew build   # produces build/libs/ultimate-villager-trade-editor-1.0.3.jar
./gradlew test    # runs the unit suite (104 tests)
```

The wrapper downloads Gradle 8.13 automatically; Fabric Loom 1.10.5 then compiles
against Minecraft 1.21.1 (Yarn `1.21.1+build.3`, Fabric Loader 0.20.1,
Fabric API 0.116.19+1.21.1).

## About `src/main/resources/assets/ultimatevillagertrades/icon.png`

The icon PNG is also a binary blob and is therefore not in this git import.
It is **not referenced by `fabric.mod.json`**, so building and running the mod
work perfectly without it; the compiled release JARs and the source ZIPs shipped
with each release do contain the icon. If you want it back in your own checkout,
copy it from the release source ZIP into
`src/main/resources/assets/ultimatevillagertrades/icon.png`.

## Verifying your build

The produced jar must be named `ultimate-villager-trade-editor-1.0.3.jar` and the
unit suite must report 104 passing tests. Integration-test batteries and the raw
server logs live under [`testing/`](testing/).
