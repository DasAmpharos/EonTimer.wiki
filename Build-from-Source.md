_This document describes how to build and import EonTimer into an IDE. You may also be interested to see Code Style and IntelliJ IDEA Editor Settings._

EonTimer uses a [Gradle](https://gradle.org/) build. The instructions below use [Gradle Wrapper](https://vimeo.com/34436402) from the root of the source tree. The wrapper script serves as a cross-platform, self-contained bootstrap mechanism for the build system.

## Before You Start
To build you will need [Git](https://help.github.com/en/articles/set-up-git) and [OpenJDK 11.0.2](https://adoptopenjdk.net/?variant=openjdk11&jvmVariant=hotspot) or later. Be sure that your `JAVA_HOME` environment variable points to the `jdk-11` folder extracted from the JDK download.

## Get the Source Code
```bash
git clone git@github.com:dylmeadows/EonTimer.git
cd EonTimer
```

## Build from the Command Line
To compile and test use:

```bash
./gradlew build
```

The first time you run the build it may take a while to download Gradle and all build dependencies, as well as to run all tests. Once you've bootstrapped a Gradle distribution and downloaded dependencies, those are cached in your `$HOME/.gradle` directory.

Gradle has good incremental build support so run without clean to keep things snappy.

## Running from the Command Line
To compile, test and run use:

```bash
./gradlew build run
```

## Import Into Your IDE
Ensure JDK 11 is configured properly in the IDE. Follow instructions for [IntelliJ IDEA](https://github.com/dylmeadows/EonTimer/blob/master/docs/import-into-idea.md).