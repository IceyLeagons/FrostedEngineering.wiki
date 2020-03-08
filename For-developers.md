## 1, Setting up your workspace
_Please note, that the plugin isn't ready yet, therefore you can't find it in the repository!_
### Maven
```xml
<repositories>
  <repository>
    <id>IceyRepo</id>
    <url>https://oss.sonatype.org/content/repositories/snapshots/</url>
  </repository>
</repositories>
```
```xml
<dependencies>
  <dependency>
    <groupId>net.iceyleagons</groupId>
    <artifactId>FrostedEngineering</artifactId>
    <version>X.X.X-SNAPSHOT</version>
  </dependency>
</dependencies>
```
### Gradle
```gradle
repositories {
    maven {
        url "https://oss.sonatype.org/content/repositories/snapshots/"
    }
}
```
```gradle
dependencies {
    implementation 'net.iceyleagons:FrostedEngineering:X.X.X-SNAPSHOT'
}
```