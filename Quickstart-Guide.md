# Build System
To start developing a web application using the SHORT framework first, choose the build system first:
* Maven
* Gradle

## Maven
Add SHORT into an existing project using Maven?
Copy this dependency into your `pom.xml` file:
```
    <dependency>
        <groupId>com.github.short-framework</groupId>
        <artifactId>short-core</artifactId>
        <version>0.9.+</version>
   </dependency>
```

## Gradle
Add SHORT into an existing project using Gradle?

### Kotlin DSL
Copy this dependency into your `build.gradle.kts` file:
`    implementation(group = "com.github.short-framework", name = "short-core", version = "0.9.+")`

### Groovy
Copy this dependency into your `build.gradle` file:
`    implementation 'org.codehaus.groovy:groovy-all:2.4.15'`

# Example
For more information check out the [official example](https://github.com/short-framework/example-tic_tac_toe) and its [wiki](https://github.com/short-framework/example-tic_tac_toe/wiki).