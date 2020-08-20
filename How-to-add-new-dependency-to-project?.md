# Add android library/deps in flipper android app

### Introduction

The Flipper project has an unusual dependency system. Our goal was:
- To use only the need libraries.
- One library version for all modules
- Transparency in making decisions about adding dependencies.

For this purpose, the Gradle extension - [Dependencies](https://github.com/Flipper-Zero/Flipper-Android-App/blob/master/buildSrc/src/main/java/Dependencies.kt) class was created in the project. The code in this class is executed at the Gradle configuration stage.

[Dependencies](https://github.com/Flipper-Zero/Flipper-Android-App/blob/master/buildSrc/src/main/java/Dependencies.kt) class is a kotlin file with some singleton object - Versions (contains versions), Libs (contains libs O_o) and other.

### The total for adding dependencies:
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