# AGENTS.md

## Cursor Cloud specific instructions

This is a minimal Java 21 Maven console application (no web server, no database, no external dependencies).

### Prerequisites

- **JDK 21** (pre-installed on the VM as OpenJDK 21)
- **Apache Maven 3.9+** installed at `/opt/apache-maven-3.9.14` with a symlink at `/usr/local/bin/mvn`. The Ubuntu-packaged `maven` (3.8.7) ships an old compiler plugin that does **not** support `maven.compiler.release`; always use the manually installed version.

### Key commands

| Action | Command |
|---|---|
| Build | `mvn -q -DskipTests package` |
| Run | `java -cp target/classes demo.Main` |
| Full verify (compile + test) | `mvn verify` |

There are no tests, no linter config, no Docker services, and no environment variables required. The project has zero external dependencies.
