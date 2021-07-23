## How to install
There are multiple methods to install Cartographer2.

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

### If you own Cartographer
You need to have maven installed.
- Download the jar
- Open a console or command prompt and navigate to the same directory as the jar
- Run this command: `mvn install:install-file -Dfile=<path-to-file> -DgroupId=io.github.bananapuncher714 -DartifactId=cartographer2 -Dversion=<version> -Dpackaging=jar -DgeneratePom=true` except replace `<path-to-file>` with the file, and `<version>` with the version of Cartographer that you are installing.
- Include this in your `dependencies`:
```xml
    <dependency>
      <groupId>io.github.bananapuncher714</groupId>
      <artifactId>cartographer2</artifactId>
      <version>{VERSION}</version>
      <scope>provided</scope>
    </dependency>
```

If you are using gradle:
```gradle
dependencies {
    compileOnly 'io.github.bananapuncher714:cartographer2:{VERSION}'
}
```

### If you do not own Cartographer
You need to have maven installed.
- Download the [API jar](https://github.com/BananaPuncher714/Cartographer2/packages/339325)
- Open a console or command prompt and navigate to the same directory as the API jar
- Run this command: `mvn install:install-file -Dfile=<path-to-file> -DgroupId=io.github.bananapuncher714 -DartifactId=cartographer2_api -Dversion=<version> -Dpackaging=jar -DgeneratePom=true` except replace `<path-to-file>` with the file, and `<version>` with the version of Cartographer API that you are installing.
- Include this in your `dependencies`:
```xml
    <dependency>
      <groupId>io.github.bananapuncher714</groupId>
      <artifactId>cartographer2_api</artifactId>
      <version>{VERSION}</version>
      <scope>provided</scope>
    </dependency>
```

If you are using gradle:
```gradle
dependencies {
    compileOnly 'io.github.bananapuncher714:cartographer2_api:{VERSION}'
}
```

### Other
If you are not using Maven or gradle, you will need to add Cartographer2 or the API jar as an external dependency.

---

# **[Next: Modules](https://github.com/BananaPuncher714/Cartographer2/wiki/Developer-Modules)**