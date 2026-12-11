## 2025-12-11 — attempt to run tests (read-only, nothing changed)

- Repo has **no** sbt/mill/gradle/maven build. Intended flow is gradient shell scripts at
  root: `./compile-base`, `./compile-test`, then `./test-all` (or `./test-ifs`, `./test-dups`,
  `./test-loops`, `./test-switches`, `./test-tern`, `./test-tc`). They call bare `scalac`/`scala`
  with `CP=asm-all-5.0.3.jar:bin`.
- Blockers found in the sandbox (all external to the repo, nothing to fix here):
  1. `asm-all-5.0.3.jar` is not committed (no *.jar in the tree, no .gitignore) — must be
     dropped into repo root manually (org.ow2.asm:asm-all:5.0.3).
  2. No JVM at all: no java/javac/scala/scalac/sbt/mvn/gradle on PATH or on disk.
  3. Network is cut (proxy returns 403 to maven central and archive.ubuntu.com), so
     neither apt nor a jar download can supply them. `sudo` works but is useless without net.
- Observed exact errors: `./compile-base` -> `line 11: scalac: command not found` (exit 127);
  `./test-all` -> `line 4: scala: command not found` (exit 127).
- Static count: `test_all` aggregates 64 cases (dups 24, ifs 25, loops 8, switches 2,
  ternaries 2, try_catches 3); none executed.
- To actually run once a JDK 8-ish + Scala 2.x and the ASM jar are present:
  `./compile-base && ./compile-test && ./test-all` (Suite.main prints `>N OK` or
  `>N PASSED` / `>N FAILED:` and exits non-zero on failure).
