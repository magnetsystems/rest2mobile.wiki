To use the generated code with your Android app, you need to make a small modification to the Gradle build file in your app.

The generated rest2mobile code depends on three libraries that aren't specified in the normal Android dependencies:
<dl>
    <dt>
        <code>com.google.android:android:4.1.1.4</code>
    </dt>
    <dd>
        An Android library that's available in the central Maven repository.
    </dd>
    <dt>
        <code>com.magnet:magnet-sdk-android:2.3.1-SNAPSHOT@aar</code>
    </dt>
    <dd>
        The rest2mobile SDK library, available as an Android archive in the central Maven repository.
    </dd>
    <dt>
        The rest2mobile library, available from Github.
    </dt>
</dl>

### Adding repositories and dependencies
To specify these dependencies, add the following code to the beginning of the <code>build.gradle</code> file in your project's <code>app/</code>:
<pre>
repositories {
    maven {
        url "http://github.com/magnetsystems/r2m"
    }
    mavenLocal()
    mavenCentral()
}
dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile("com.magnet:magnet-sdk-android:2.3.1-SNAPSHOT@aar") {
        transitive = true
    }
    compile("com.google.android:android:4.1.1.4") {
       transitive = true
    }
}
</pre>
<p>
<strong>Note:</strong> In the <code>dependencies</code> section, the first <code>compile</code> element <code>compile fileTree(dir: 'libs', include: ['*.jar'])</code> may already be in your
<code>build.gradle</code> file. You should remove the existing entry.
<h2>Rebuild the Project</h2>
Once you update <code>build.gradle</code>, rebuild your project by selecting <bold>Build > Rebuild Project</bold> from the main menu.