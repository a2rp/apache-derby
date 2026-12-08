# Chapter 007: Choose a Derby Distribution and Layout

## What you will learn

- Choose a binary distribution for ordinary learning and application use.
- Understand the usual purpose of Derby's `bin`, `lib`, `demo`, and `docs` folders.
- Recognize the difference between engine, client, and tool libraries.
- Inspect the files you actually received instead of guessing their names.

## Choose one consistent distribution

A distribution is a packaged set of files for a particular Derby release. For a beginner who wants to run the tools or connect a Java program, a binary distribution is usually the simplest starting point. A source distribution contains project source code and is intended for people who want to inspect or build that source. It is not necessary just to run SQL examples.

Derby is retired, and its final release is available on an as-is basis. Choose the release based on the Java version your project must use. Keep the files from that one release together. Do not combine an embedded engine JAR from one release with a network client JAR from another.

The archive's exact files can differ by release and packaging format. Treat these names as common examples, then inspect your own extracted directory.

## A typical distribution layout

```text
db-derby-version-bin/
  bin/       command wrappers or helper scripts
  demo/      sample programs or databases
  docs/      manuals and API documentation, when included
  lib/       Derby Java archive files
```

The `lib` directory is important when a Java application needs Derby classes. The `bin` directory may contain convenience scripts. The `demo` directory can provide examples. A package may move, omit, or rename files, so use its actual contents as the source of truth.

## Common library roles

| Common file name | General role |
| --- | --- |
| `derby.jar` | Core embedded database engine and embedded driver classes |
| `derbyclient.jar` | Network client JDBC driver classes |
| `derbynet.jar` | Network Server components |
| `derbytools.jar` | Interactive SQL and other tool classes in distributions that include it |
| `derbyrun.jar` | Convenience entry point for running tools and server commands |
| `derbyshared.jar` | Shared classes used by some distribution layouts |
| `derbyoptionaltools.jar` | Optional tools in layouts that package them separately |

This table explains the broad purpose of common names, not a complete dependency recipe for every release. In particular, modular Java packaging and release-specific dependencies can affect the exact runtime class path. Use a consistent set of libraries and follow the instructions for the version you chose.

## Example 1: Inspect a library folder in PowerShell

If `DERBY_HOME` points to the distribution root, list the JARs with:

```powershell
Get-ChildItem -LiteralPath "$env:DERBY_HOME\lib" -Filter '*.jar' |
    Select-Object -ExpandProperty Name
```

You may see several JAR files. Their presence does not mean every application should place every JAR on its class path. Pick the files needed for the mode and tools, and keep their versions consistent.

## Example 2: Inspect the same folder in a Unix-like shell

```sh
find "$DERBY_HOME/lib" -maxdepth 1 -type f -name '*.jar' -print
```

The command only lists files. It does not modify the distribution.

## Example 3: Decide which mode libraries to investigate

For a small embedded application, begin by inspecting the embedded engine library and the tool runner. For a separate client and server, inspect the client driver on the client side and the server components on the server side. Exact supporting libraries vary by release.

```text
Embedded practice: engine library + the tools needed for practice
Network practice:  client libraries on client, server libraries on server
```

Avoid copying the entire `lib` folder into a source directory. Keep third-party libraries in a dedicated folder or use a build tool's dependency mechanism when appropriate. Chapter 034 will show a clear JDBC project setup.

## Example 4: Binary package versus source package

Use a **binary package** when your goal is to run Derby utilities or write an application against the released engine. Use a **source package** only when you specifically want the source code or have a reason to build from source. Editing the source package will not automatically change the database JARs already used by a Java program.

## Avoid common package mistakes

- Extracting multiple releases into one folder and mixing their JARs.
- Setting `DERBY_HOME` to the archive file rather than the extracted directory.
- Setting `DERBY_HOME` to `lib` instead of its parent distribution directory.
- Assuming every distribution includes exactly the same scripts and documentation.
- Adding every JAR to every application without understanding the driver mode.
- Treating sample files or demo databases as production data.

## Key ideas

- Choose a distribution that matches your Java runtime and use case.
- Binary distributions are the usual choice for running tools and application examples.
- `lib` contains Java archive files; other folders may hold scripts, examples, and documentation.
- Embedded engine, network client, Network Server, and tools have different roles.
- Keep JAR files from one release together and inspect the actual package contents.

## Exercises with solutions

### Exercise 1

You only want to run SQL examples. Do you need to build Derby from source?

**Solution:** No. A compatible binary distribution is the simpler choice for running the tools and SQL examples.

### Exercise 2

Where would you look first for Derby Java libraries in a typical extracted distribution?

**Solution:** Look in the distribution's `lib` directory, while checking the actual layout of the package you extracted.

### Exercise 3

Why should you not mix `derby.jar` from one release with `derbyclient.jar` from another release?

**Solution:** The classes and protocols may not match. Use a consistent set from one Derby release to avoid class-loading and compatibility failures.

### Exercise 4

Does finding `derbynet.jar` in a folder prove that the Network Server is currently running?

**Solution:** No. The JAR contains server components, but a server process must be started separately before clients can connect.

### Exercise 5

What is the purpose of inspecting the archive instead of relying only on a remembered file list?

**Solution:** Package contents can vary across releases and formats. Inspection reveals which scripts, tools, and libraries are actually available in the installed distribution.

## Coding challenge with solution

### Challenge: List the JAR files in `DERBY_HOME`

Write a small Java program that reads `DERBY_HOME`, lists the names of `.jar` files in its `lib` folder in alphabetical order, and prints a helpful message if the variable or folder is missing.

### One solved answer

Save as `DerbyJarInventory.java`:

```java
import java.io.IOException;
import java.nio.file.DirectoryStream;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class DerbyJarInventory {
    public static void main(String[] args) throws IOException {
        String home = System.getenv("DERBY_HOME");
        if (home == null || home.trim().isEmpty()) {
            System.out.println("Set DERBY_HOME first.");
            return;
        }

        Path lib = Paths.get(home, "lib");
        if (!Files.isDirectory(lib)) {
            System.out.println("Library folder not found: " + lib);
            return;
        }

        List<String> names = new ArrayList<String>();
        try (DirectoryStream<Path> files = Files.newDirectoryStream(lib, "*.jar")) {
            for (Path file : files) {
                names.add(file.getFileName().toString());
            }
        }
        Collections.sort(names);

        if (names.isEmpty()) {
            System.out.println("No JAR files found in " + lib);
        } else {
            for (String name : names) {
                System.out.println(name);
            }
        }
    }
}
```

Compile and run it with `javac DerbyJarInventory.java` followed by `java DerbyJarInventory`. It reports file names only. It does not prove that the selected JARs are compatible with one another.
