# AGENTS.md

## Cursor Cloud specific instructions

This repo is a single Maven module (`SM2/`) — a Java cryptography toolkit (SM2 elliptic-curve, AES, Diffie-Hellman, hashing, encrypted zip, SCP helpers). It is a library/CLI, not a server: there is no web server, database, or long-running service to start.

### Java version (important, non-obvious)
- `SM2/pom.xml` compiles to Java 7 bytecode (`<source>7</source>`/`<target>7</target>`). Modern JDKs (17/21) reject this with `Source option 7 is no longer supported`.
- The VM has both JDK 8 and JDK 21 installed. The default `java`/`javac` alternative is set to **JDK 8**, so `mvn` uses JDK 8 out of the box and compilation works. Do not switch the default to JDK 21 (or set `JAVA_HOME` to JDK 21) or the build breaks.

### Build / test / run (from `SM2/`)
- Compile: `mvn compile`
- Run reliable tests: `mvn test -Dtest='tests#SM2_TEST+TestAES_128'`
- Run the SM2 demo app: `mvn exec:java -Dexec.mainClass=method.SM2.SM2Utils -Dexec.classpathScope=compile`
- No lint tooling is configured; `mvn compile` is the closest static check.

### Test caveats (non-obvious)
- Do NOT run the full `mvn test`. In `src/test/java/tests.java`, `testZipDe`/`testZipEn`/`testComp2txt` use hardcoded Windows paths (`D:\...`) and `scpTest` connects to a live remote SSH host — these fail or hang on Linux. Only `SM2_TEST` and `TestAES_128` are self-contained and reliable.
