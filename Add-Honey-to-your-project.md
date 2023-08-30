To add Honey to your project, add the following lines of code to your build.gradle or pom.xml:

### Gradle
```java
repositories {
    maven {
	name = "Sonatype"
	url = "https://s01.oss.sonatype.org/content/repositories/releases/"
    }
}

dependencies {
    implementation("io.github.thewebcode:Honey:1.2.1")
}
```

### Maven

```groovy
<repositories>
    <repository>
        <id>releases</id>
        <name>sonatype</name>
        <url>https://s01.oss.sonatype.org/content/repositories/releases/</url>
    </repository>
</repositories>
<dependencies>
    <dependency>
        <groupId>io.github.thewebcode</groupId>
        <artifactId>Honey</artifactId>
        <version>1.2.1</version>
    </dependency>
</dependencies>
```
