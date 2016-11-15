SRML uses [jitpack.io](https://jitpack.io) for distribution, so you'll need to add it to your project's root `build.gradle` repository list if it's not already there:

```groovy
allprojects {
    repositories {
        ...
        maven { url "https://jitpack.io" }
    }
}
```

Next, simply add SRML to your app module's `build.gradle` dependency list:

```groovy
dependencies {
    compile 'com.github.jasonwyatt:SRML:-SNAPSHOT'
}
```