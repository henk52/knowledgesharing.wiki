# Java quick notes

## gradle

#### Referencing the username password in build.graddle, via properties

in ~/.gradle/gradle.properties put:
* mavenUser=
* mavenPassword=

"secure" it with: chmod 600 ~/.gradle/gradle.properties

Put the following in the build.graddle file:
```
repositories {
    maven {
        credentials {
            username "$mavenUser"
            password "$mavenPassword"
        }
        url = 'https://XXX/maven-release'
    }
    flatDir {
        dirs 'libs/'
    }
    jcenter()
}
```

#### Referencing 



### IntelliJ

* gradle cache is in ~/.graddle/caches

