# ZenWave360 Maven releases

Maven repository with ZenWave360 releases, served at https://www.zenwave360.io/maven-releases/

Releases are published here and to Maven Central from the same build. Kotlin Multiplatform
libraries publish only their `-jvm` artifacts to Central; the full set (root module, `-js`) is here.

```xml
<repository>
  <id>zenwave-releases</id>
  <url>https://www.zenwave360.io/maven-releases/</url>
  <snapshots><enabled>false</enabled></snapshots>
</repository>
```

Releases are immutable. Snapshots live in https://github.com/ZenWave360/maven-snapshots
