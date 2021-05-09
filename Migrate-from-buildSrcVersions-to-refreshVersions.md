I migrated those projects to make sure buildSrcVersions is working correctly

[https://github.com/http4k/http4k](https://github.com/http4k/http4k)

[https://github.com/forem/DEV-Android](https://github.com/forem/DEV-Android)

[https://github.com/sanogueralorenzo/Android-Kotlin-Clean-Architecture](https://github.com/sanogueralorenzo/Android-Kotlin-Clean-Architecture)

[https://github.com/reduxkotlin/redux-kotlin](https://github.com/reduxkotlin/redux-kotlin)

Result: **It just works, yeahh!**

I have four pull requests ready

... I mean waiting for release 0.10.0 to be published

## How to migrate

- I checked out refreshVersions in the `main` branch, I changed `versions.txt` to *0.10.0* and published to maven local
- Checkout a project in visual studio code,  create a branch refreshVersions
- Search in the gradle build files `Versions.` is used. If yes, inline the versions.
- Look at the blocks `buildscript { .... }` and `plugins { ... } `. They also may use something defined in the buildSrc module. If yes, inline the values.
- Add this configuration

```
// settings
pluginManagement {
    repositories {
        gradlePluginPortal()
        mavenLocal() 
    }
}
plugins {
    // See https://jmfayard.github.io/refreshVersions
    id("de.fayard.refreshVersions") version "0.10.0"
}

refreshVersions {
    enableBuildSrcLibs()
}
```

- Remove the old stuff from build.gradle
```diff
-plugins {
-    id("de.fayard.buildSrcVersions") version "0.3.2"
-}

-buildSrcVersions {
-    someOption = "somevalue"
-}
```

- try it out

```bash
./gradlew help
./gradlew buildSrcVersions
./gradlew help
./gradlew refreshVersions
./gradlew help
```

- commit everything, except the pluginManagement block and buildSrcLibs

```diff
-pluginManagement {
-   repositories {
-       gradlePluginPortal()
-       mavenLocal() 
-   }
-}
-buildSrcVersions {
-    enableBuildSrcLibs()
-}
```