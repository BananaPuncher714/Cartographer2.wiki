## How to install
There are multiple methods to install Cartographer2.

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

### If you would like to use Github Packages
If you do not want to install the jars to your local repository, you can authenticate with [Github Packages](https://docs.github.com/en/free-pro-team@latest/packages/guides/configuring-apache-maven-for-use-with-github-packages).
- Generate a token at https://github.com/settings/tokens/new?scopes=read:packages&description=GPR%20for%20Gradle
- Open your `~/.m2/settings.xml` file
- Add this to the settings, but replace `USERNAME` with your username and `TOKEN` with the token you just generated:
```xml
  <servers>
    <server>
      <id>github</id>
      <username>USERNAME</username>
      <password>TOKEN</password>
    </server>
  </servers>
```
- Add this repository to your project's pom.xml
```xml
        <repository>
          <id>cartographer2</id>
          <name>GitHub BananaPuncher714 Apache Maven Packages</name>
          <url>https://maven.pkg.github.com/BananaPuncher714/Cartographer2</url>
        </repository>
      </repositories>
```
- Add this to your `dependencies` and replace VERSION with the version of the API that you are using:
```xml
<dependency>
  <groupId>io.github.bananapuncher714</groupId>
  <artifactId>cartographer2_api</artifactId>
  <version>{VERSION}</version>
</dependency>
```

### Other
If you are not using Maven or gradle, you will need to add Cartographer2 or the API jar as an external dependency.

---

# **[Next: Modules](https://github.com/BananaPuncher714/Cartographer2/wiki/Developer-Modules)**