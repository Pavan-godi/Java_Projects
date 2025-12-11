# Java_Learning_Projects

A starter repository for learning Java with small projects and exercises. It contains a minimal Maven-based project, a sample Main class, and a unit test. The repository is designed so you can add small exercises, modules, or learning notes under organized directories.

Highlights
- Java 17 ready
- Maven build system
- Sample Main program and JUnit 5 test
- MIT license

Quick links
- Repository: https://github.com/Pavan-godi/Java_Learning_Projects

Prerequisites
- Java 17 (JDK)
- Maven 3.6+
- Git

Getting started (clone)
1. Clone the repo:
   git clone https://github.com/Pavan-godi/Java_Learning_Projects.git
2. Enter the directory:
   cd Java_Learning_Projects

Build
- Build the project and produce a jar:
  mvn -B package

Run
- Run the sample Main class:
  java -cp target/Java_Learning_Projects-1.0-SNAPSHOT.jar com.pavan.Main
- Or run with Maven:
  mvn -q exec:java -Dexec.mainClass="com.pavan.Main"

Tests
- Run all unit tests:
  mvn -q test

Project structure
- pom.xml — Maven build file
- src/main/java/com/pavan/Main.java — sample main application
- src/test/java/com/pavan/MainTest.java — sample JUnit test
- README.md — this file
- LICENSE — MIT license
- .gitignore — ignores build artifacts and IDE files

How to add a new exercise
1. Create a new package under src/main/java/com/pavan/exercises (for example src/main/java/com/pavan/exercises/arrays).
2. Add a new class with a main method or helper classes.
3. Add tests under src/test/java/com/pavan/exercises to keep exercises verifiable.
4. Add a short README or README.md under the exercise folder describing the goal and example usages.

Contributing
- Keep changes small and focused (one exercise or improvement per commit).
- Add tests for exercises you add or modify.
- Use clear commit messages, e.g. "feat: add array-rotation exercise with tests".
- Open issues for larger proposals or changes.

License
This project is licensed under the MIT License — see the LICENSE file for details.

Contact
- Owner / maintainer: Pavan-godi
