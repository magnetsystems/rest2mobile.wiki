To use the generated code with your Android app, you need to make a small modification to the Gradle build file in your app.

The generated rest2mobile code depends on three libraries that aren't specified in the normal Android dependencies:

1. <code>com.google.android:android:4.1.2</code><br>
   An Android library that's available in the central Maven repository.

2. <code>com.magnet:com.magnet:r2m-sdk-android:1.0.0@aar</code><br>
   The rest2mobile SDK library, available as an Android archive in the central Maven repository.

3. The rest2mobile library, available from GitHub.

### Add repositories and dependencies

* Add a "maven" paragraph in the "repositories" paragraph, for example:

````
repositories {
    maven {
        url "http://prod-af01.magnet.com:8081/artifactory/public/"
    }
    mavenLocal()
    mavenCentral()
}
````
* Add the Maven dependency to the SDK-lite in the "dependencies" paragraph, for example:
````
dependencies {
    compile("com.magnet:r2m-sdk-android:1.0.0@aar") {
        transitive = true
    }
}
````
<strong>Note:</strong> In the <code>dependencies</code> section, the first <code>compile</code> element <code>compile fileTree(dir: 'libs', include: ['*.jar'])</code> may already be in your build.gradle file. Remove the existing entry.

### Rebuild the project

Once you update the build.gradle file, rebuild your project by selecting<br>
<b>Build > Rebuild Project</b> from the main menu.

**Next:** [[Generate-rest2mobile-code | Generate rest2mobile code ]]