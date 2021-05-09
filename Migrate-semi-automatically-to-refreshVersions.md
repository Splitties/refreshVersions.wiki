I migrated those projects to make sure refreshVersions is working correctly

- https://github.com/corona-warn-app/cwa-app-android
- https://github.com/duckduckgo/Android

## Add the plugin and enable buildSrcLibs

I checked out refreshVersions in the `main` branch, I changed `versions.txt` to *0.10.0* and published to maven local

```
pluginManagement {
    repositories {
        gradlePluginPortal()
        mavenLocal() 
    }
}

plugins {
    // See https://jmfayard.github.io/refreshVersions
    id 'de.fayard.refreshVersions' version '0.10.0'
}

refreshVersions {
    enableBuildSrcLibs()
}
```

## Run buildSrcLibs

`./gradlew buildSrcLibs`

Then delete the `buildSrc` folder

We do this because `buildSrcLibs` is able to generate `versions.properties` with all the versions of your libraries.

Beware that they are not used yet because the versions are still hardcoded


## Use regexp to replace in build.gradle

- `:[0-9.]+'` with `:_'`
- `:[0-9.]+"` with `:_"`
- `:\$[a-zA_Z]+[vV]ersion'` with `:_'`
- `:\$[a-zA_Z]+[vV]ersion"` with `:_"`

## Verify the app still works

duh

## Remove stuff and commit


```diff
-pluginManagement {
-    repositories {
-        gradlePluginPortal()
-        mavenLocal() 
-    }
-}

plugins {
    // See https://jmfayard.github.io/refreshVersions
    id 'de.fayard.refreshVersions' version '0.10.0'
}

-refreshVersions {
-    enableBuildSrcLibs()
-}
```