# Chapter 006: Install and Verify Apache Derby

## What you will learn

- Choose a Derby package that matches the Java runtime available to your project.
- Extract the package and identify its important files.
- Set `DERBY_HOME` for a terminal session.
- Run Derby's system information tool to check the setup.
- Diagnose common setup mistakes without changing unrelated settings.

## Read the compatibility note first

Derby is a retired project. The final release is Derby 10.17.1.0, which is intended for Java 21 and higher. Derby 10.16.1.1 is the release line for Java 17 and higher. Older Derby versions have different Java requirements. These releases are available on an as-is basis, and the project no longer provides future development or bug-fix releases.

For this learning course, select a Derby distribution only after checking the Java version it supports. Record both versions in your practice project. A driver compiled for one Java baseline might not work with a different runtime. Do not copy a version number from another computer and assume your setup is identical.

## Before installing

Check the Java tools first:

```text
java -version
javac -version
```

Both commands should report versions. If you are using Derby 10.17.1.0, use a compatible Java 21 or later runtime. If your application is constrained to Java 17, choose a Derby release whose stated requirements match it, and understand that older releases have their own limitations.

## Install by extracting a distribution

The typical beginner workflow is:

1. Obtain the chosen Derby binary distribution through your normal trusted software process.
2. Extract the archive to a directory that you can write to.
3. Identify the extracted top-level folder.
4. Set `DERBY_HOME` to that folder for your terminal session.
5. Run `sysinfo` and check that Java and Derby are detected.

The exact folder name depends on the package. It may look similar to:

```text
db-derby-10.17.1.0-bin/
  bin/
  demo/
  docs/
  lib/
```

The `lib` folder commonly contains Derby JAR files such as `derby.jar` and `derbyrun.jar`. A package can include additional tools and drivers. Always inspect the package you actually extracted instead of assuming every archive has the same contents.

## Set `DERBY_HOME` for one PowerShell window

This temporary setting applies only to the current PowerShell session:

```powershell
$env:DERBY_HOME = 'C:\tools\db-derby-10.17.1.0-bin'
Test-Path "$env:DERBY_HOME\lib\derbyrun.jar"
```

If `Test-Path` prints `True`, PowerShell found the expected runner JAR at that location. Change the example path to your extracted folder.

To set it temporarily in Windows Command Prompt:

```bat
set DERBY_HOME=C:\tools\db-derby-10.17.1.0-bin
dir "%DERBY_HOME%\lib\derbyrun.jar"
```

In a Unix-like shell:

```sh
export DERBY_HOME="$HOME/tools/db-derby-10.17.1.0-bin"
test -f "$DERBY_HOME/lib/derbyrun.jar" && echo "Runner found"
```

Temporary variables are useful while learning because they do not permanently alter the computer's environment. A later terminal window will need its own setting.

## Verify with `sysinfo`

The Derby `sysinfo` utility displays information about the Java environment and Derby libraries it can find.

PowerShell:

```powershell
java -jar "$env:DERBY_HOME\lib\derbyrun.jar" sysinfo
```

Windows Command Prompt:

```bat
java -jar "%DERBY_HOME%\lib\derbyrun.jar" sysinfo
```

Unix-like shell:

```sh
java -jar "$DERBY_HOME/lib/derbyrun.jar" sysinfo
```

Check that the output identifies a Java runtime and Derby libraries. The detected locations and exact text will vary. This command checks that the utility can start; it does not prove that every network, security, database, or application configuration is correct.

## Example 1: Read a successful verification

Suppose `sysinfo` reports a Derby version and lists the Java home directory. This means the runner JAR started and found the Java runtime. Record the reported Derby release and the output of `java -version`:

```text
Derby release: 10.17.1.0
Java runtime:  21.x
```

The `21.x` text is a placeholder for the version printed on your own computer. Use the actual output when recording your environment.

## Example 2: Fix a wrong `DERBY_HOME`

If the command reports that it cannot find `derbyrun.jar`, inspect the folder:

```powershell
Get-ChildItem -LiteralPath $env:DERBY_HOME
Get-ChildItem -LiteralPath "$env:DERBY_HOME\lib"
```

If the archive created a nested folder, `DERBY_HOME` may point one level too high or too low. Set it to the directory that contains the `lib` folder. Do not rename JAR files to make a path appear correct.

## Example 3: Diagnose an incompatible Java runtime

If a Derby utility reports an unsupported Java version or fails while loading classes, compare the actual versions:

```text
java -version
javac -version
```

Then compare them with the requirements for the exact Derby release you extracted. It is possible for an IDE to use one Java installation while the terminal uses another. Correct the intended JDK or runtime selection rather than randomly copying JARs between installations.

## Use the runner without changing `CLASSPATH`

For introductory tool commands, the distribution's `derbyrun.jar` can invoke utilities such as `ij` and `sysinfo`:

```powershell
java -jar "$env:DERBY_HOME\lib\derbyrun.jar" ij
```

This is convenient for learning because it avoids setting a global `CLASSPATH`. Later, when Java application examples need Derby classes, the course will show how to provide their library path explicitly.

## Common installation mistakes

- Setting `DERBY_HOME` to the `lib` folder instead of the distribution root.
- Using a path that contains a typo or points to a folder that was not extracted.
- Forgetting to quote a path that contains spaces.
- Running commands in a terminal opened before a temporary variable was set.
- Mixing Derby JAR files from different versions.
- Assuming that a successful `sysinfo` run means a database server is running.
- Installing an old release without checking its Java requirements or maintenance status.

## Key ideas

- Match the Derby release to the Java runtime before installing it.
- Derby 10.17.1.0 is the final release line for Java 21 and higher; Derby is retired.
- `DERBY_HOME` should point to the distribution root, usually the folder containing `lib` and `bin`.
- `derbyrun.jar sysinfo` is a useful first verification check.
- A successful tool launch does not mean every application or server setting is configured.

## Exercises with solutions

### Exercise 1

What folder should `DERBY_HOME` point to if the distribution folder contains `bin`, `docs`, and `lib`?

**Solution:** It should point to the distribution folder that contains those directories, not to `bin` or `lib` itself.

### Exercise 2

What does `java -jar "$env:DERBY_HOME\lib\derbyrun.jar" sysinfo` check?

**Solution:** It checks that Java can start the Derby runner and that the utility can report information about the runtime and Derby libraries it finds. It does not prove that a Network Server is running or that an application can connect to a database.

### Exercise 3

`java -version` works, but `derbyrun.jar` fails to start. Name two things to inspect.

**Solution:** Confirm that `DERBY_HOME` points to the correct extracted distribution root and that `lib\derbyrun.jar` exists there. Also verify that the selected Derby release supports the Java runtime in use.

### Exercise 4

Why is it risky to copy a random `derby.jar` into an installation containing different Derby libraries?

**Solution:** The JARs may belong to different releases and may contain incompatible engine, tool, or client classes. Use a consistent set from one chosen distribution.

## Coding challenge with solution

### Challenge: Build a Derby installation check

Write a Java program that reads `DERBY_HOME`, checks whether `lib/derbyrun.jar` exists, and prints a useful success or failure message. It should handle a missing environment variable without crashing.

### One solved answer

Save this as `DerbyInstallCheck.java`:

```java
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;

public class DerbyInstallCheck {
    public static void main(String[] args) {
        String home = System.getenv("DERBY_HOME");
        if (home == null || home.trim().isEmpty()) {
            System.out.println("DERBY_HOME is not set.");
            return;
        }

        Path runner = Paths.get(home, "lib", "derbyrun.jar");
        if (Files.isRegularFile(runner)) {
            System.out.println("Derby tool runner found: " + runner);
        } else {
            System.out.println("Runner not found. Check DERBY_HOME: " + runner);
        }
    }
}
```

Compile and run it from the directory containing the source file:

```text
javac DerbyInstallCheck.java
java DerbyInstallCheck
```

Set `DERBY_HOME` in the same terminal before running the program. The program only checks one file's presence. Run `sysinfo` as a separate step to confirm that the utility can start.
