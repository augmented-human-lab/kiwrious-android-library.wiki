# Install library from Github packages [Obsolete]

- Grab the latest package name and version from [here](https://github.com/augmented-human-lab/kiwrious-android-library/packages/872446)
- Create `github.properties` file in your project root folder and add below values into `github.properties` file
```groovy
gpr.usr=GITHUB_USER
gpr.key=GITHUB_TOKEN
```
- Make sure `github.properties` file is added to gitIgnore
- Create github developer token with `package read` , `repo` permissions
- Replace `GITHUB_USER` and `GITHUB_TOKEN` with github username and developer token
- Add/Merge below code sniplets to your gradle.build file and update values

```groovy
android {
   defaultConfig {
      minSdkVersion 26
   }
}
```

```groovy
dependencies {
   implementation 'org.ahlab.kiwrious.android:kiwrious-sdk:0.0.18'
}
```

```groovy
def githubProperties = new Properties()
githubProperties.load(new FileInputStream(rootProject.file("github.properties")))
```

```groovy
repositories {
   maven {
       name = "GitHubPackages"
       url = "https://maven.pkg.github.com/augmented-human-lab/kiwrious-android-library"
       credentials {
           username = githubProperties['gpr.usr'] ?: System.getenv("GPR_USER")
           password = githubProperties['gpr.key'] ?: System.getenv("GPR_API_KEY")
       }
   }
}
```