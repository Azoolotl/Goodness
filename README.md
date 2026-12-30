# Goodness

A Java 21 project built with Gradle.

## Build locally

Install JDK 21 and Gradle 8.14.3, then run:

```bash
gradle clean build
```

The compiled library JAR is written to:

```
build/libs/goodness-1.0.0.jar
```

Java source files belong in `src/main/java`. Tests belong in `src/test/java`.

## GitHub Actions

Pushing to `main), opening a pull request against `main`, or manually starting
the **Build JAR** workflow compiles the project and publishes the JAR as a
workflow artifact named `goodness-jar`.
