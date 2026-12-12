# Java — programming basics (intro exercises)

Small console exercises (`Main` package): arrays, loops, input handling,
sorting/searching, conditionals and string splitting. These are the
pre-assignment practice files that Java A1–A4 build on.

## What the assignment was

Pre-assignment practice for Domein A Level 1 (no module PDF in this
folder): the same basics the A1 module teaches — variables and
operations, conditionals, loops, arrays, input handling, searching and
sorting — as standalone console programs (`helloworld`, `Array`,
`ConsoleApp`, `Search`, `Sorting`, `FinalV2`, …). A1 then packages
these into assignments.

## Stack after modernization

- Temurin JDK 25 (see `..\SDK\temurin-jdk-25.0.5.1+2`), plain `javac` —
  no dependencies, no GUI
- Verified clean compile (0 errors, 0 deprecation warnings); no source
  changes were needed

## Run

```powershell
..\SDK\temurin-jdk-25.0.5.1+2\bin\javac.exe -d out\classes (Get-ChildItem -Recurse -Filter *.java).FullName
..\SDK\temurin-jdk-25.0.5.1+2\bin\java.exe -cp out\classes Main.helloworld
```

## Verify

`Main.helloworld` prints `Hello World`; interactive exercises read from
stdin as originally written.
