### All project dependencies described in [Dependencies](https://github.com/Flipper-Zero/Flipper-Android-App/blob/master/buildSrc/src/main/java/Dependencies.kt) file.

### 3 steps to add new dependency to project
1. Add dependency version in `Versions` object
```kotlin
// Dependencies.kt

object Versions {
    const val MY_DEPENDENCY_NAME = "0.0.1"
}

object Libs {
}
```
2. Declare dependency in `Libs` object
```kotlin
// Dependencies.kt

object Versions {
    const val MY_DEPENDENCY = "0.0.1"
}

object Libs {
    const val MY_DEPENDENCY = "com.mydepencency.com:${Versions.MY_DEPENDENCY }"
}
```
3. Use it
```gradle
// build.gradle

dependencies {
    implementation Libs.MY_DEPENDENCY 
}
```