# build.gradle changes

In order to use Dagger 2 w/ Kotlin it's necessary to use 'kapt` instead of `annotationProcessor` (which is what works in Java. 

1. [Kotlin website directions for Android and Dagger 2](https://kotlinlang.org/docs/tutorials/android-frameworks.html). 
1. [Dagger 2 page on Android for **Java**](https://github.com/google/dagger#android-gradle).

So, in `build.gradle`:
1. `kapt` has to be added as a plugin
2. `annotationProcessor` has to be replaced by 'kapt'

```
apply plugin: 'kotlin-kapt'

ext {
    dagger2_version = '2.17'
}

dependencies {
    // Basic Dagger 2 (required)
    implementation "com.google.dagger:dagger:$dagger2_version"
    kapt "com.google.dagger:dagger-compiler:$dagger2_version"

    // dagger.android package (optional)
    implementation "com.google.dagger:dagger-android:$dagger2_version"
    kapt "com.google.dagger:dagger-android-processor:$dagger2_version"

    // Support library support (optional)
    kapt "com.google.dagger:dagger-android-support:$dagger2_version" // support libraries
}
```

# Custom scopes

http://lundgren.io/blog/closer-look-at-scopes-in-dagger-2/
https://www.techyourchance.com/dagger-2-scopes-demystified/