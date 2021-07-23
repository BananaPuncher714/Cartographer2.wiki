## How to install
You can use the maven repository, or download the [API jar](https://repo.aaaaahhhhhhh.com/releases/io/github/bananapuncher714/cartographer2_api) and add it as a dependency.

### Maven
Add this to your `pom.xml`:
```xml
<repositories>
  <repository>
    <id>BananaPuncher714 Repository</id>
    <url>https://repo.aaaaahhhhhhh.com/releases</url>
  </repository>
</repositories>
```

Add this to your dependencies where `{VERSION}` is the version of Cartographer2 that you want to use.
```xml
<dependency>
    <groupId>io.github.bananapuncher714</groupId>
    <artifactId>cartographer2_api</artifactId>
    <version>{VERSION}</version>
    <scope>provided</scope>
</dependency>
```

### Other
If you are not using Maven or gradle, you will need to add Cartographer2 or the API jar as an external dependency.

---

# **[Next: Modules](https://github.com/BananaPuncher714/Cartographer2/wiki/Developer-Modules)**