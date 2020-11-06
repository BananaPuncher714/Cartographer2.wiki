## How to install
If using maven or gradle, you will need to install it to your local repository first. Either you can build the project yourself, or install the jar directly.

### Installing to your local repository
Open a console, and navigate to the same directory as the jar. Then, run this command: `mvn install:install-file -Dfile=<path-to-file> -DgroupId=io.github.bananapuncher714 -DartifactId=Cartographer2 -Dversion=<version> -Dpackaging=jar -DgeneratePom=true` except replace `<path-to-file>` with the file, and `<version>` with the version of Cartographer that you are installing.

Alternatively, you can choose to use the [Cartographer2 API](https://github.com/BananaPuncher714/Cartographer2/packages/339325), which uses Github Packages for deployment.

### Maven
Once you have Cartographer2 installed into your local repository, add this as a dependency:
```xml
    <dependency>
      <groupId>io.github.bananapuncher714</groupId>
      <artifactId>cartographer2</artifactId>
      <version>{VERSION}</version>
      <scope>provided</scope>
    </dependency>
```

### Gradle
```gradle
dependencies {
    compileOnly 'io.github.bananapuncher714:cartographer2:{VERSION}'
}
```

### Other
Add the Cartographer jar as an external library

---

# **[Next: Modules](https://github.com/BananaPuncher714/Cartographer2/wiki/Developer-Modules)**